# RBAC Design Document

## Introduction

There are often situations where access to EntroQ should be restricted to certain users. One may want, for example, to only allow certain users to claim from a certain queue, while allowing other users to add tasks to that queue, but not to delete them.

This implies that a role-based access control mechanism should be in place for EntroQ, which minimally allows for

- Authorization information to be passed with each request
- Controls based on actions (e.g., modify-insert, claim, list) and objects (e.g., queue equality, queue pattern match, system stats)

Ideally, this system will stand the test of time, allowing for changes in security policies without constantly editing the EntroQ code itself, and allowing multiple authentication systems to be used for producing authorization for a given user or group.

## Design

To ensure flexibility and some degree of standardization, the [Open Policy Agent](https://openpolicyagent.org) will be supported, and authorization tokens will be accepted in the gRPC context as opaque values passed on to a running agent as configured in service flags.

