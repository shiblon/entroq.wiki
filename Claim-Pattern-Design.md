# Claim Pattern Design

The current `Claim` operation allows a list of queues to be specified, which are claimed from on a random basis. This allows for things like "fast lanes" to be implemented without starvation, working like an express line in an amusement park: by virtue of being a shorter line, everything in that line gets serviced more quickly while the longer line still makes progress. This approach is useful and works well. There are, however, some potential use cases for a different way of specifying multiple claim queues for a single worker: a queue "pattern". This document outlines a proposed design for specifying claim queues using a set of patterns, in addition to the existing list of queues. This proposal explicitly does *not* aim to remove the ability to have a strict-equality version of testing for queue suitability in the claims process.

## Motivation

There are times when the desired worker queues are not known at compile time. For example, it may be that a worker should listen on *one or more* queues with a common prefix. This could grant some significant flexibility to systems that need to introduce, if only for a short time, e.g., for testing, an extra fast lane that normally does not exist, and is not expected to exist again (of course, this is ripe for abuse, so the ability for RBAC to specify precise queue names accessible by certain users will be an important consideration).

Occasionally it makes sense to specify that producers of tasks all use their own individual queues, but to have a worker load balance between them all. This can allow, for example, users to be given their own output queues with individual RBAC policies for those users, while the system processes them all, no matter when or how they appear, so long as they match an expected pattern.

This idea was originally motivated by the need for fast lane behavior in a system that did not have fast lane queues listed in any worker flags. If it had been possible to specify a pattern for the worker's target queues, it would have been possible to create and test fast lanes without restarting workers and disrupting ongoing tasks. The user-specific use case came up shortly thereafter, where a small set of workers needed to service an unknown number of user queues in roughly round-robin fashion. In short, it would have been useful for workers to be configured once to run on multiple queues simply for purposes of load balancing, where everyone's work gets slightly more laggy, but the system continues making progress across multiple queues. Since the actual queue names were not known ahead of time, this was impossible to do without disruptive reconfiguration events for every added user.

## Possible Issues

This proposal has a couple of issues of note. Pattern-based claim behavior was considered when the multi-queue functionality was originally introduced, as a more general solution to the problem. It was originally rejected for one important reason: it requires runtime awareness of queue existence for each claim. This need is driven by the subscription behavior of the system: multiple queues are subscribed to, and if any of them match, then any waiters are notified when something is inserted into one of them.

Furthermore, in-memory implementations of the queue system are not indexed for patterns; they are simply maintained in a hash structure, which uses equality checks to find relevant queues for claims. The postgres-based implementation would not present much of a problem, provided that the pattern syntax is easily converted to an indexable value, but the in-memory implementation could require traversing the entire set of queue names for each claim, checking for pattern matches.

Rather than create a design for this at the time, it was deemed safer to simply use a list of known queue names and call it a day.

The in-memory case is not expected to be a common production use case, however, and the issues there can be mitigated by allowing some lag time between the introduction of a new queue and it being added to a claim list. In fact, it would be possible to implement queue patterns using only a side process that lists queue names and filters them based on the pattern, providing them periodically to the worker to update its claim queries. Similar changes could be made to the subscription service, but with some added race conditions that may not be desirable.

## Alternatives Considered

There is a recipe that can act like a queue pattern watcher without imposing any additional behavioral constraints on the system itself. Consider a worker `wOriginal` that watches a single queue (or known set of queues, as is supported now). If it becomes desirable to have this worker suddenly load balance across any queues that match a pattern, it is possible to create a new worker (not using existing worker library functionality, but a brand new implementation) called `wFanIn` that does the following:

- Periodically list queues, match against pattern, and produce a match list.
- Run a worker process against that match list, update every time a new match list is produced.
- Each time a task is pulled from the match list, push it into the `wOriginal` queue.
- Try not to fill that queue up (so take breaks between claims if the `wOriginal` queue is getting beyond a certain nominal size).

This pattern can be quite effective, but is hard to implement. The reason the current proposal is under consideration is that this use case is likely to be somewhat *common*, and the solution is likely to be fairly subtle using existing primitives. Adding a new claim query for queue patterns provides a new and powerful primitive that makes this trivial to accomplish.

Combining this with RBAC policies that have awareness of patterns can allow safety to be built in, as well.

## Implementation Notes

To implement this change, the following will need to be done:

- Add `QueuePatterns` to the `ClaimQuery` structure, with new query syntax. The existing `Queues` field would continue working strictly on equality checks.
  - This is a small change. It may be beneficial to just change the meaning of the `Queues` field to always be a pattern, and to have an escaping strategy added for pattern characters. This would allow the protocol not to change, but would introduce a backward incompatibility for folks using pattern characters in their queue names. This is not likely to be common.
- The backend `TryClaim` functions will need to learn about patterns (postgres WHERE clause change, in-memory queue search change).
  - For Postgres, we would want to be very careful to ensure that a pattern can be converted into a WHERE clause that is performant given the index structure (or that admits a performant index)
  - For in-memory, if we accept that we are iterating over all queue heaps instead of just over the queues list (and generating that list), we can do this trivially.
- The `Waiter` interface will need to accept patterns.
  - This is trivial to do if we simply change the meaning of `Queues`, otherwise we will need to augment that interface.
- The `subq` implementation will need to accept patterns.
  - This might be tricky. The `subq` implementation is very subtle. It currently relies on each queue name having its own listeners attached, and this implies that listeners know the queues of interest *before they wait on them*.

This last point is absolutely critical. If setting up notifications for a queue name pattern is impossible or difficult or not performant, this proposal must be abandoned. The backend implementation of `TryClaim` is usually straightforward, the semantics of escaping and queue names are pretty simple, but notification is not trivial in the slightest.

## Notification Possibilities

One possibility is to have listeners unsubscribe periodically (they already do this, with an escape valve timeout) and resubscribe with a new queue list, generated by asking for non-empty queues matching their patterns. This is likely to put a pretty significant load on the queue service, however, because it will require queue listing by any listener on a frequent interval. There is not currently a way to subscribe to changes in the queue list (e.g., when a queue becomes empty, or a new queue appears because its first task arrives).

Furthermore, there is a subtle issue with a listener watching for a queue pattern whose match list is empty, but becomes non-empty later. An entirely new mechanism for idling until the queue list changes would need to be introduced just to handle this possibility.

The current subscription mechanism has two parts, which need to be described in order to understand the proposed change. These parts are `Notify` and `wait`.

The `Notify` action is designed to be as fast as possible, completely non-blocking, so that task insertion does not wait around for someone to pick it up (particularly if nobody is listening). In other words, inserting a new task should not have to wait on consumers in any way. Task producers should not have to care whether there is anyone listening.

The `Notify` action carries out the following steps:

- Lock the list of queues for a short time. During that time, do
- Find the structure for the queue of interest (you can only notify on a single queue).
- If nobody is listening, quit, release the lock.
- Start a goroutine that, in the background, attempts to push the notification onto the queue's listener channel, or quits if it can't after a given time.

Thus, the actual push happens in the background, and is attempted multiple times, so long as there are listeners on that channel (if not, it gives up). This allows `Notify` to be very fast, at the expense of a short-lived goroutine.

The `Wait` action is significantly more complex, involving a cleanup goroutine in addition to a looping condvar check:

- Add a listener to each of the specified queues (`Wait` can wait on a list of queues)
- In a loop checking on the "claim worked" condition (initially `false`)
  - Construct a `select` statement (using reflection) that waits on all of those notification channels in separate cases, with context and timeout trapdoors,
  - Bail out of the context was canceled,
  - Or continue around to the condition check if not. If true, all done, exit the function.

The condition function has side effects, namely it produces a claimed task if there is one. This is essential to the operation of the notification: checking the condition produces a desired side effect when that condition is true.

Making this work for queue patterns has obvious issues. First, the `subq` implementation keeps track of notification channels, one per queue of interest. This allows for notification on one queue to not starve a notification for another, which is very important: many workers can be notified (essentially) at the same time for multiple task insertions into different queues. Without this mechanism, queue notification would be more highly linearized, potentially.

### Possible Solution 1: Randomized Notify over Pattern Channels

The existing implementation keeps a channel per queue of interest. This effectively requires equality checks on the `Notify` semantics: one queue is notified, and one channel receives that notification. But, if all waiters were subscribing not to queues, but to queue *patterns*, then the subscription functionality would work precisely as before: they would wait on a list of channels in a dynamic `select` statement, on a condition that fires when a successful claim is made (on a pattern, of course).

The primary difference here is that `Notify` does not have exactly 1 or 0 candidate channels to notify anymore: it now has potentially many *matching* channels to notify on, and must select one of them.

The current behavior of `Notify` is a little bit more complex than was described previously. It first checks that there are any listeners on the channel of interest (matching the exact queue name). If there are no listeners on that single channel, it quits. The background routine in which notification is actually performed has to check that condition in a loop, as well, while attempting to push a value onto a channel that may or may not have any listeners (or even exist), relying on `select` behavior for `nil` channels (always block) being the same as a channel with no listeners. After a short time sleeping, it checks whether there are listeners, and tries again if there are, or drops the notification on the floor if there are not.

Thus `Notify` can drop notifications without any trouble if nobody cares about them.

This behavior is achievable in the new pattern-based regime. Instead of notify checking only a single queue (now a *pattern*), it would have to iterate through all known patterns, filter on those that match and those that do not, and produce a randomized list of queue patterns to notify.

It would then, much in the same way that `Wait` does, dynamically construct a `select` statement that simultaneously tries to push onto all of the relevant channels, with the first success causing the others to fail. If a timeout occurs instead, then the list of random channels would be checked to see if any of them have a listener, the list would be reduced to those that do, and the loop would start again.

Currently, the non-background work done in `Notify` can be moved inside the goroutine. There is a performance optimization in place right now that doesn't even create the goroutine if the channel does not exist or nobody is listening to it. This optimization, which fails to create a goroutine when there is no chance that `Notify` can trigger any listener claims, is not strictly necessary, as goroutines are cheap to create and destroy when they are not performing blocking IO, as is the case here (they are only potentially blocking on mutexes and channels, and thus do not need to be given an entire thread).

Thus, `Notify` can remain very fast from the caller's perspective, at the expense of some slight additional RAM being used in cases where there are no listeners at all that match the queue receiving the insertion. This may be a reasonable tradeoff.

Pros:
- No change to the highly subtle `Wait` function is required: listening is simply done on patterns instead of names.
- This might be a nice extension of the concept in general, and it is backward compatible with "just do equality checks", so long as wildcard characters are not common in queue names (likely).
- The introduction of a new queue does not incur any additional wait penalty. If it matches a pattern, a waiter will be notified *immediately*, even if this is the first task ever to appear in that queue.

Cons:
- Patterns may overlap, so possibly multiple notifications will need to be computed and sent in every `Notify` call.
- A prior optimization is removed: when there are no listeners on relevant queue, either a linear search through patterns must be done, slowing down insertion, or a goroutine will be created where none was needed before, resulting in slightly increased memory and CPU load for creation and cleanup of a goroutine.

### Possible Solution 2: Convert Patterns to Lists

In this possible solution, the `TryClaim` behavior would still change to understand patterns natively as before, but no changes would be made to `subq` at all. All of the changes would be in the implementation of the *condition function* given to the `Wait` function.

In `WaitTryClaim`, the condition function currently reads like this (simplified for the purposes of this discussion):

```go
var task *Task, condErr error
cond := func() bool {
  task, condErr = backendClaim(ctx, claimQuery)
  return task != nil || condErr != nil
}
```

If the condition function is `false`, then the `Wait` loop quits, one way or another. Otherwise it goes around again, `select`ing on the channels that represent queues it is waiting on. Remember, the structure of `Wait` looks like this (simplified for discussion):

```go
// Attempt to claim something from the queues, if failed, wait on channels.
for !cond() {
  cases := constructSelect(listeners)
  chosen, _, _, := reflect.Select(cases)
  if chosen == 0 {
    // Context canceled (because it's the first entry in the constructed select).
    return fmt.Errorf("subq wait multi: %w", ctx.Err())
  }
  // All other cases trigger another test of the condition, which causes a claim to be attempted.
}
```

The constructed select has a trapdoor after (by default, configurable) 30 seconds, in which case it goes around again even if nothing else fired. This can be taken advantage of the fact that `Wait` adds listeners when it starts, and removes them when it quits, and that a context timeout causes it to quit immediately.

Thus, we can change the `WaitTryClaim` `cond` function without changing `subq` *at all*, by having it periodically check the queue names in the system, get a list of matching ones, and try again every time the context is canceled. The complete current implementation is now shown below, for comparison with the proposed change:

```go
func WaitTryClaim(ctx context.Context, eq *ClaimQuery, tc BackendClaimFunc, w Waiter) (*Task, error) {
	var (
		task    *Task
		condErr error
	)
	pollTime := eq.PollTime
	if pollTime == 0 {
		pollTime = DefaultClaimPollTime
	}
	if err := w.Wait(ctx, eq.Queues, pollTime, func() bool {
		// If we get either a task or an error, time to stop trying.
		task, condErr = tc(ctx, eq)
		return task != nil || condErr != nil
	}); err != nil {
		return nil, errors.Wrap(err, "wait try claim")
	}
	if condErr != nil {
		return nil, errors.Wrap(condErr, "wait try claim condition")
	}
	return task, nil
}
```

The proposed change would look something like this:

```go
func WaitTryClaim(ctx context.Context, eq *ClaimQuery, tc BackendClaimFunc, w Waiter) (*Task, error) {
	var (
		task    *Task
		condErr error
	)
	pollTime := eq.PollTime
	if pollTime == 0 {
		pollTime = DefaultClaimPollTime
	}

	cancelTime := 2 * pollTime
	for {
		oneShotCtx, cancel := context.WithTimeout(ctx, cancelTime)
		// TODO: move to a function to get proper defer behavior.
		defer cancel()

		queues := computeQueuesFromPatterns(eq.Queues)
		if len(queues) == 0 {
			select {
			case <-time.After(cancelTime):
				continue
			case <-ctx.Done():
				return nil, errors.Wrap(err, "wait try claim, no matching queue wait")
			}
		}

		if err := w.Wait(oneShotCtx, queues, pollTime, func() bool {
			// If we get either a task or an error, time to stop trying.
			task, condErr = tc(ctx, eq)
			return task != nil || condErr != nil
		}); err != nil {
			if IsCanceled(err) && ctx.Err() == nil {
				// Our child context was canceled, not the parent. We should go
				// around again, recomputing the queue list.
				continue
			}
			return nil, errors.Wrap(err, "wait try claim")
		}
		if condErr != nil {
			return nil, errors.Wrap(condErr, "wait try claim condition")
		}
	}

	return task, nil
}
```

This is obviously a bit more complex than before, but conceptually it is pretty straightforward. First, we _compute_ the queue list instead of just setting up patterns, relying on the implicit equality checking behavior of `subq` without changing it at all. Additionally, instead of only canceling the `Wait` if the parent context is canceled, we create a child context and pass that in (`oneShotCtx`) with its very own timeout, here set to be 1 minute by default (twice the normal polling time). We then start a loop that only terminates if the parent context is canceled, an error occurs, or our task is found.

If the child context is canceled, we timed out waiting for one of the queues to have an available task, so we go around again, recomputing the queue list in case something has changed (a queue became empty, or new matching queues were added). We then execute the normal `Wait` routine once more, this time with a possibly different list.

This allows us to respond to changes in available queues in the system, albeit with some lag: the `computeQueuesFromPatterns` function has to make a request to the system to enumerate all matching queues for the given patterns, each time around the loop. This is not likely to produce a large or slow response, but it can result in possibly costly network round trips (as does each trip around the polling loop). That said, it can be tuned to not generate too much extra traffic.

Pros:
- No change to the subtle semantics of `subq`, which is useful in its own right.

Cons:
- Introduces additional latency and network requests to enumerate matching queues, and does not respond quickly when queues are added or deleted.