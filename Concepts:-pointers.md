Pointers in `list-toolkit`.

# Concepts

Pointers wrap a node reference and expose an API to remove, insert before/after, and navigate forward/backward.

# Minimally supported API

| Method              | Description                                                              | Complexity | List | SList |
| ------------------- | ------------------------------------------------------------------------ | :--------: | :--: | :---: |
| `list`              | return the list it points to                                             |   _O(1)_   |  ✔   |   ✔   |
| `node`              | return the node it points to                                             |   _O(1)_   |  ✔   |   ✔   |
| `nextNode`          | return the next node                                                     |   _O(1)_   |  ✔   |   ✔   |
| `prevNode`          | return the previous node                                                 |   _O(1)_   |  ✔   |   ✔   |
| `isPrevNodeValid()` | return a boolean value indicating whether the previous node is available |   _O(1)_   |  ✔   |   ✔   |
| `next()`            | move the pointer to the next node                                        |   _O(1)_   |  ✔   |   ✔   |
| `prev()`            | move the pointer to the previous node                                    |   _O(1)_   |  ✔   |   ✔   |

Supported by pointers of `List`, `SList`, `ExtList`, `ExtSList`, and their value-based variants.

# When pointers are invalidated

A pointer becomes invalid when its node is removed from the list or moved to another list. This can happen through the list API, the pointer itself, or another pointer to the same list.

Pointers remain valid as long as the list is unmodified. When mutating via a node, that pointer updates correctly but other pointers do not — use caution.

# SLL pointer notes

Many operations require the previous node, supplied at construction and updated by some operations. If unavailable, those operations throw. Check with `isPrevNodeValid()`.

Without a valid previous node: no backward movement, no insert-before, no previous-node access.

# DLL pointer notes

`isPrevNodeValid()` is always `true`.

# Full API

Supported by pointers of `List`, `SList`, and their value-based variants:

| Method                | Description                                                              | Complexity | List | SList |
| --------------------- | ------------------------------------------------------------------------ | :--------: | :--: | :---: |
| `isHead`              | return a boolean value indicating whether the pointer points to the head |   _O(1)_   |  ✔   |   ✔   |
| `clone()`             | return a copy of the pointer                                             |   _O(1)_   |  ✔   |   ✔   |
| `removeCurrent()`     | remove the node the pointer points to                                    |   _O(1)_   |  ✔   |   ✔   |
| `addBefore(value)`    | insert a value/node before the current one                               |   _O(1)_   |  ✔   |   ✔   |
| `addAfter(value)`     | insert a value/node after the current one                                |   _O(1)_   |  ✔   |   ✔   |
| `addNodeBefore(node)` | insert a node before the current one                                     |   _O(1)_   |  ✔   |   ✔   |
| `addNodeAfter(node)`  | insert a node after the current one                                      |   _O(1)_   |  ✔   |   ✔   |
| `insertBefore(list)`  | insert a compatible list before the current node                         |   _O(1)_   |  ✔   |   ✔   |
| `insertAfter(list)`   | insert a compatible list after the current node                          |   _O(1)_   |  ✔   |   ✔   |

External list pointers do not support these methods.
