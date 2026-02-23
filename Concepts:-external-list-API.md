This document describes the conceptual API for external (headless) lists in the `list-toolkit` library.

# Concepts

`ExtList`, `ExtSList`, `ExtValueList`, `ExtValueSList` are all objects used to manipulate external lists.
External lists are defined as a data structure that is a circular doubly or singly linked list.
Unlike `List` or `SList`, they do not have a header node. Essentially `ExtList`, `ExtSList` and
their value-based versions are similar to pointers and can point to any node in the list.

It is possible to have several external lists pointing to the same list, even the same node. Of course,
it is subject of possible invalidation rules similar to pointers. See [Concepts: pointers](./Concepts:-pointers) for details.

# Generic inspection API

This API is modelled after the corresponding [Concepts: list API](./Concepts:-list-API).

| Method                              | Description                                        | Complexity | ExtList | ExtSList |
| ----------------------------------- | -------------------------------------------------- | :--------: | :-----: | :------: |
| `constructor(head = null, options)` | create a new list                                  |   _O(1)_   |    ✔    |    ✔     |
| `isNodeLike(node)`                  | check if a node is compatible with this list       |   _O(1)_   |    ✔    |    ✔     |
| `isCompatible(list)`                | check if a list is compatible with this list       |   _O(1)_   |    ✔    |    ✔     |
| `isCompatibleNames(options)`        | check if two lists have compatible link names      |   _O(1)_   |    ✔    |    ✔     |
| `isCompatiblePtr(ptr)`              | check if a pointer is compatible with this list    |   _O(1)_   |    ✔    |    ✔     |
| `isCompatibleRange(range)`          | check if a range is compatible with this list      |   _O(1)_   |    ✔    |    ✔     |
| `isEmpty`                           | check if the list is empty                         |   _O(1)_   |    ✔    |    ✔     |
| `isOne`                             | check if the list has only one node                |   _O(1)_   |    ✔    |    ✔     |
| `isOneOrEmpty`                      | check if the list has only one node or it is empty |   _O(1)_   |    ✔    |    ✔     |
| `head`                              | actual pointer to a list node or `null`            |   _O(1)_   |    ✔    |    ✔     |
| `front`                             | get the first node (an alias to `head`)            |   _O(1)_   |    ✔    |    ✔     |
| `back`                              | get the last node                                  |   _O(1)_   |    ✔    |    ✔     |
| `range`                             | get the range of the list                          |   _O(1)_   |    ✔    |    ✔     |
| `ptrRange`                          | get the pointer range of the list                  |   _O(1)_   |         |    ✔     |
| `getLength()`                       | get the length of the list                         |   _O(n)_   |    ✔    |    ✔     |

`head`, `front`, `back`, `range` and `ptrRange` can return `null` if the external list is unattached.
The external list is empty if `head` is `null`. Otherwise, the external list is never empty.

# Head manipulation API

| Method         | Description                      | Complexity | ExtList | ExtSList |
| -------------- | -------------------------------- | :--------: | :-----: | :------: |
| `attach(head)` | attach an external circular list |   _O(1)_   |    ✔    |    ✔     |
| `detach()`     | detach the list                  |   _O(1)_   |    ✔    |    ✔     |

# Helper methods API

Helper methods

This API is modelled after the corresponding [Concepts: list API](./Concepts:-list-API).

| Method                     | Description                                    | Complexity | ExtList | ExtSList |
| -------------------------- | ---------------------------------------------- | :--------: | :-----: | :------: |
| `makePtr(node)`            | create a new pointer                           |   _O(1)_   |    ✔    |    ✔     |
| `makePtrFromPrev(prev)`    | create a new pointer from its previous node    |   _O(1)_   |    ✔    |    ✔     |
| `adoptNode(node)`          | adopt a node                                   |   _O(1)_   |    ✔    |    ✔     |
| `adoptValue(value)`        | adopt a value by creating a value node         |   _O(1)_   |    ✔    |    ✔     |
| `normalizeNode(node)`      | normalize a node                               |   _O(1)_   |    ✔    |    ✔     |
| `normalizeRange(range)`    | normalize a range                              |   _O(1)_   |    ✔    |    ✔     |
| `normalizePtrRange(range)` | normalize a pointer range                      |   _O(1)_   |         |    ✔     |
| `syncPrev()`               | synchronize the reference of the previous node |   _O(n)_   |         |    ✔     |

# Pointer-like API

This API is modelled after the corresponding [Concepts: pointers](./Concepts:-pointers).

| Method                  | Description                                                              | Complexity | ExtList | ExtSList |
| ----------------------- | ------------------------------------------------------------------------ | :--------: | :-----: | :------: |
| `isPrevNodeValid()`     | return a boolean value indicating whether the previous node is available |   _O(1)_   |    ✔    |    ✔     |
| `next()`                | move the pointer to the next node                                        |   _O(1)_   |    ✔    |    ✔     |
| `prev()`                | move the pointer to the previous node                                    |   _O(1)_   |    ✔    |    ✔     |
| `removeCurrent()`       | remove the node the pointer points to                                    |   _O(1)_   |    ✔    |    ✔     |
| `addBefore(value)`      | insert a value/node before the current one                               |   _O(1)_   |    ✔    |    ✔     |
| `addAfter(value)`       | insert a value/node after the current one                                |   _O(1)_   |    ✔    |    ✔     |
| `addNodeBefore(node)`   | insert a node before the current one                                     |   _O(1)_   |    ✔    |    ✔     |
| `addNodeAfter(node)`    | insert a node after the current one                                      |   _O(1)_   |    ✔    |    ✔     |
| `insertBefore(extList)` | insert a compatible list before the current node                         |   _O(1)_   |    ✔    |    ✔     |
| `insertAfter(extList)`  | insert a compatible list after the current node                          |   _O(1)_   |    ✔    |    ✔     |

# Additional pointer-like API

| Method                   | Description                          | Complexity | ExtList | ExtSList |
| ------------------------ | ------------------------------------ | :--------: | :-----: | :------: |
| `removeNodeBefore(node)` | remove a node before the current one |   _O(1)_   |         |    ✔     |
| `removeNodeAfter(node)`  | remove a node after the current one  |   _O(1)_   |    ✔    |    ✔     |
| `moveBefore(node)`       | move a node before the current one   |   _O(1)_   |    ✔    |    ✔     |
| `moveAfter(node)`        | move a node after the current one    |   _O(1)_   |    ✔    |    ✔     |

# List-like API

This API is modelled after the corresponding [Concepts: list API](./Concepts:-list-API).

| Method                      | Description                      |  Complexity  | ExtList | ExtSList |
| --------------------------- | -------------------------------- | :----------: | :-----: | :------: |
| `clear(drop)`               | clear the list                   |              |    ✔    |    ✔     |
| `clear(false)`              | clear the list                   |    _O(1)_    |    ✔    |    ✔     |
| `clear(true)`               | clear the list and isolate nodes |    _O(n)_    |    ✔    |    ✔     |
| `removeNode(node)`          | remove a node                    |    _O(1)_    |    ✔    |   ✔\*    |
| `removeRange(range, drop)`  | remove a range                   |              |    ✔    |   ✔\*    |
| `removeRange(range, false)` | remove a range                   |    _O(1)_    |    ✔    |   ✔\*    |
| `removeRange(range, true)`  | remove a range and isolate nodes |    _O(k)_    |    ✔    |   ✔\*    |
| `extractRange(range)`       | extract a range                  |    _O(1)_    |    ✔    |   ✔\*    |
| `extractBy(condition)`      | extract nodes by a condition     |    _O(n)_    |    ✔    |    ✔     |
| `reverse()`                 | reverse the list                 |    _O(n)_    |    ✔    |    ✔     |
| `sort(lessFn)`              | sort the list                    | _O(n log n)_ |    ✔    |    ✔     |

# Iteration API

This API is modelled after the corresponding [Concepts: list API](./Concepts:-list-API).

| Method                                | Description                    | Complexity | ExtList | ExtSList |
| ------------------------------------- | ------------------------------ | :--------: | :-----: | :------: |
| `[Symbol.iterator]()`                 | get a default iterator         |   _O(1)_   |    ✔    |    ✔     |
| `getIterator(range = {})`             | get an iterator                |   _O(1)_   |    ✔    |    ✔     |
| `getValueIterator(range = {})`        | get a value iterator           |   _O(1)_   |    ✔    |    ✔     |
| `getNodeIterator(range = {})`         | get a node iterator            |   _O(1)_   |    ✔    |    ✔     |
| `getPtrIterator(range = {})`          | get a pointer iterator         |   _O(1)_   |    ✔    |    ✔     |
| `getReverseIterator(range = {})`      | get a reverse iterator         |   _O(1)_   |    ✔    |          |
| `getReverseValueIterator(range = {})` | get a reverse value iterator   |   _O(1)_   |    ✔    |          |
| `getReverseNodeIterator(range = {})`  | get a reverse node iterator    |   _O(1)_   |    ✔    |          |
| `getReversePtrIterator(range = {})`   | get a reverse pointer iterator |   _O(1)_   |    ✔    |          |

# Meta helpers API

This API is modeled after the corresponding [Concepts: list API](./Concepts:-list-API).

| Method                 | Description                                 | Complexity | ExtList | ExtSList |
| ---------------------- | ------------------------------------------- | :--------: | :-----: | :------: |
| `clone()`              | clone the list                              |   _O(n)_   |    ✔    |    ✔     |
| `make()`               | make a new compatible list                  |   _O(1)_   |    ✔    |    ✔     |
| `makeFrom(values)`     | make a new compatible list from an iterable |   _O(n)_   |    ✔    |    ✔     |
| `makeFromRange(range)` | make a new compatible list from a range     |   _O(1)_   |    ✔    |    ✔     |

# Static helpers API

This API is modeled after the corresponding [Concepts: list API](./Concepts:-list-API).

| Method                      | Description                      | Complexity | ExtList | ExtSList |
| --------------------------- | -------------------------------- | :--------: | :-----: | :------: |
| `from(values, options)`     | make a new list from an iterable |   _O(n)_   |    ✔    |    ✔     |
| `fromRange(range, options)` | make a new list from a range     |   _O(1)_   |    ✔    |    ✔     |
