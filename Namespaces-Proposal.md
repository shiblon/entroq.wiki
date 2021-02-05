# Namespaces Proposal

EntroQ allows arbitrary strings to be used as queue names, but examples tend toward making them look like POSIX paths. This lends a feel of hierarchy and order to queue names that can be quite helpful in some settings.

Because EntroQ is a central component of asynchronous communication systems, there is an implied multi-tenancy to its use that has, until now, not been explicitly considered. Currently, if multi-tenancy is desired, where multiple systems coexist with multiple queues each, and interact only rarely, the best and safest approach has been to stand up multiple postgres databases and place a single EntroQ server in front of each of them. In this way, a "namespace" is really a completely separate instance.

This has advantages in simplicity and clear boundaries: one EntroQ does not interact with another in any way. The service is very lightweight, Postgres can be made to handle many databases with separate connection pools for each EntroQ service without loss of efficiency (as there is no need for query cache sharing between namespaces in this scenario), and namespaces are simply network addresses.

The disadvantage is that atomic operations _between_ namespaces cannot be accomplished when partitioned EntroQ instances are present: they do not interact. This means, among other things, that moving a task from one namespace to another, or atomically deleting a task in one namespace while inserting into another, is not possible in a race-condition-free way.

This proposal suggests several possible alternatives for namespaces within a single EntroQ instance, including a "stay the course" option.

## Proposal 1: Stay the Course

The "stay the course" option is to simply use recipes and make path prefixes a more explicit component of the EntroQ worker and EntroQ client code. Currently, if someone wants a namespace, they could decide, as an organization, that all paths must start with something like

`/ns/mynamespace/`.

When combined with RBAC pattern-based queue access enforcement, this can allow an organization to not only define, but enforce, namespace-based access policies: they simply do pattern matching on the queue name prefix.

The problem is that explicit understanding of this prefix must then be encoded into every client of EntroQ. Workers must know that they should not, for example, prefix their paths with `err/` when moving a task into an error queue: they would have to at best move it to the end of the namespace prefix. Clients, who might not want to have namespace prefixing scattered throughout their listing and other code, would have to do so anyway: any queue of interest must be prefixed with the appropriate namespace name in all cases.

That said, the primary concern is with the worker, which might need to make error queue mapping simpler in the face of namespaced access: we would like to avoid having to specify two RBAC policies for every namespace: one that has the namespace proper, and one that uses an error prefix, for example: ideally the error queue mapping function would be able to say "make it a prefix" and have the it appear as `/ns/mynamespace/err` because the worker has namespace knowledge built in.

To accomplish this "stay the course" approach, it might suffice to have a new `WorkerOption` function called `WithWorkerNamespace`. This would accept a prefix like `/ns/mynamespace` when the worker is created, and thereafter any queue name will be appended to it using standard path joining semantics. This would affect the list of queues provided to the worker, as well as the input to `ErrQMap` and the way that its output is interpreted (as a suffix to the fixed prefix).

Doing so would make it simple to specify queue names without always having explicit mention of the namespace prefix.

This could also be used in the `EntroQ` client library itself. Specifying a similar `WithNamespace` function for the EntroQ client library, which the worker can access, would serve to manage both. EntroQ functions to remove the namespace and add it back would be provided, and the worker would be changed to simply use those (rendering the `WithWorkerNamespace` option unnecessary).

In the client library case, any reference to any kind of queue, whether starting with `/` or not, would be joined with the namespace prefix automatically, unless it already starts with the namespace prefix.

Pros:
- The namespace is just part of the queue name, making all other mechanics the same.
- This is easy to understand and convenient to use.
- RBAC can continue using only queue patterns to determine access.
- No database or backend changes need to be made. It is only a client-visibility thing.

Cons:
- It's a bit of a fake. We aren't really doing namespaces, we're doing queue prefixes.
- It wouldn't hide namespaces from things like `Queues` and `Tasks`, and anything that inspects a task's queue will get the whole name, namespace included, which might mean there is a lot of prefix removal code sprinkled throughout. We would likely need to try this before knowing how big the impact would be.
- Automatic path manipulation can be fraught with peril.
- Organizations have to decide on how their namespaces will look, and it won't necessarily be clear (without care taken) whether a namespace is empty.

## Proposal 2: First-Class Namespaces

Another option is to make namespaces a first-class citizen in EntroQ. This would require several changes:

- The `Task` and `TaskData` types would need to grow a new `Namespace` field, including the protobuf equivalents.
- Backends would need to learn about namespaces, and change their table or internal structures to match not only on queue names, but namespaces as well.
- All queue-spec config options would need to include the namespace, or grow a new option that specifies both. Traditionally this means "namespaces won't be used at all", but it also means that, when used, the semantics are very clear.
- SubQ would need to learn about namespaces, or we would need to send it prefixed queue names so it wouldn't have to (this is likely fine).
- For the [[RBAC-Proposal]], namespaces would need to be included in the authorization information sent to the policy agent.

Adding a new field is not a breaking change for API clients: they simply won't specify the new field, it will be empty, and everything will be in the default blank namespace. That is not a problem. When users determine that they want namespaces, they can upgrade their client, and it will suddenly be available to them on the server, which might have been upgraded earlier.

Pros:
- Explicit is often much better than implicit.
- No parsing of paths (`subq` can only be fed pre-compiled patterns that include the namespace as a prefix, and would be notified similarly)
- Deciding not to use namespaces is clear and explicit: an empty namespace is easy to see as part of the task itself, and there is no need to come up with a suitably flexible prefix scheme that is backward compatible.

Cons:
- It's one more field in the `Task`, which is always something to be carefully considered: cruft is cruft.
- Backends have to get even more intelligent than they already are (probably not a big deal?).

## Proposal 3: Arbitrary Key=Value Path Components

Another approach that might be a bit unconventional is to allow `key=value` path components that not only form part of the queue name, but also have the opportunity to influence how that queue is treated.

This would go beyond namespaces and get into specialized queue behavior. For example, one can imagine the following patterns:

- `ns=mynamespace`: specify the namespace, likely required to be the first component of a queue name, as it is special.
- `ttl=2h`: specify that a process looking at this queue should delete any tasks whose create time is more than 2 hours ago.
- `type=singleton`: specify that inserting a second task into this queue should generate an error.

This could be a very powerful way of handling not only namespaces, but also other aspects of a queue that might be worthy of exploring in the future.

If this change were to be made, the following would be impacted:

- EntroQ libraries would need to check for `ns=` and enforce that it be the first component of a path.
- EntroQ libraries could have a new config added, as in the first proposal, specifying `WithNamespace` to ensure that all queue operations have the namespace added, unless overridden.

This approach has several advantages, including the fact that *no other changes would be needed until new keys were added*. In the case of `ttl=`, for example, it would be the job of a special worker to recognize that, and would not be necessary for the EntroQ libraries themselves to care: it's just another path component. Similarly, for `type=singleton`, it could be advisory until first-class support was added to cause errors on insert when a task already exists in that queue: it's just another string.

The implementation of namespaces using `ns=name` semantics in the first path component is compelling for other reasons and may end up making the most sense of all of the proposals.

Pros:
- Easy to implement.
- Does not require immediate changes to anything in any of the mechanics: it uses queue names, provides a simple semantic that is sensible to humans.
- This could be used immediately as a recipe, with convenience methods (`WithNamespace`) and enforcement of position added later.
- The semantics are clear: empty namespaces or missing namespaces are easily determined and compared to namespaces that are present.
- It is easy to add sensible helper functions like `Namespace` to the `Task` and `TaskData` types to allow them to be extracted (or added, similarly).

Cons:
- Queue paths now need to be parsed to be fully understood. (Not likely an issue.)
- For the first time, a queue name can be wrong (enforcement might fail).

To overcome that last con, we *could* allow the `ns=` parameter to appear in any part of a queue name. This would allow any queue name to be used, still, and namespaces would still work, but pattern matching would potentially become much less efficient: RBAC would need to look for it anywhere in the string, and Postgres would potentially need to do pattern matching in a way that is not left-anchored, which can decrease claim and iteration efficiency dramatically. It is anticipated that most people, in keeping with common POSIX path semantics, would naturally want `ns=` to be at the beginning of the queue name, however.

Another option would be to automatically *move* the `ns=` portion to the front when found elsewhere in a queue name. The various configuration options and ways of creating a `Task` can be altered to normalize the queue name and push necessary parameters forward. This would affect anything that accepts a queue name or a queue pattern: these would all need to be normalized before use.

Magic, implicit behavior is typically frowned upon for good reasons: it makes it hard to reason about the system. In this case, it appears to be safer and clearer to simply return an error anywhere an invalid name is detected. Allowing some queue names to be wrong (because `ns=` is in an invalid position) is, in this case, not likely to break existing use cases, because `/ns=something/` is not likely to be a path component in the first place.

It is therefore assumed that enforcement is a sound strategy, and that providing convenience methods for adding a namespace prefix or extracting one from a queue name will be sufficient for most needs.

## Decision Summary (Tentative)

The parameter-based approach is both the most flexible and least impactful to the code, while also being clear for users, unsurprising in its behavior, and easy to grow into. It also leaves the door open for future improvements without additional disruption, as key=value parameters can be used for other kinds of queue configuration that are easy to see by simply inspecting the queue's name.

One possible downside is that parameter path components have the opportunity to proliferate in this scenario, but it is not expected that there will ever be many of these: queues are intentionally an ephemeral concept in EntroQ, and adding large amounts of configuration to them would push them more toward a first-class concept of their own. This is undesirable and would likely indicate that EntroQ is the wrong tool for the job at hand.

## NOTE After Implementation Attempt

Commit https://github.com/shiblon/entroq/commit/379659bb4aea22980f61ff53d26efed771f735c8 has the change that provides a `queues` module that can be used to manipulate queue names easily, and adds `Namespace` functions to the `Task` and `TaskData` objects. It is merely a convenience, informational only, that helps to get useful values from queue names in a correct and consistent way.

After poking around at the potential for including a `WithDefaultNamespace` option for the client, it became clear that there was a significant issue: there is, in that scenario, no way to say "I need to write a task with no namespace at all". An empty namespace results in `/ns=` being prepended to a queue name, and unless we start polluting the entire set of libraries and helpers with "namespace choice" functions, the experience will be inconsistent at best and incredibly frustrating at worst. The workaround would be to create another client with no namespace restrictions, but that essentially means that people would _always_ choose to do that, rather than carry two clients around for queue interoperability.

The decision made after that was to leave the convenience functions for queue names in place, but to keep the client module free of them (no `Namespace` functions on `Task` and `TaskData`). The proper way to ensure that namespaces are correctly used is actually to implement the [[RBAC Proposal]], where enforcement of "this namespace is yours" drives behavior, not "this is super convenient and I love it", since that is unobtainable.

The change removing the task and task data fields is in commit https://github.com/shiblon/entroq/commit/547d33ffdc38343db9d4fc2e3f2889dcf8bd292b.