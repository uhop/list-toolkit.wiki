This document describes the conceptual API for the `list-toolkit` library.

# Concepts

The `list-toolkit` works with circular lists. It can convert NT (`null`-terminated) lists to circular lists and back. The toolkit provides the following types of lists:

- Doubly and singly linked lists:
  - Doubly linked lists: `List`, `ValueList`, `ExtList`, `ExtValueList`.
  - Singly linked lists: `SList`, `ValueSList`, `ExtSList`, `ExtValueSList`.
- List with an explicit header, or header-less circular lists:
  - Lists with a header: `List`, `ValueList`, `SList`, `ValueSList`.
  - Header-less lists: `ExtList`, `ExtValueList`, `ExtSList`, `ExtValueSList`.
    - Header-less lists are used to manipulate external lists. They are similar to pointers.
- Value lists are similar to containers for arbitrary values. Other lists are used to manipulate external objects by modifying them in-place.
  - Value lists: `ValueList`, `ValueSList`, `ExtValueList`, `ExtValueSList`.
  - Node lists: `List`, `SList`, `ExtList`, `ExtSList`.

All lists are customizable by options, which specify what string names or symbols should be used to link nodes.

The legend:

- Arguments:
  - `options` - an options object
    - for doubly linked lists it includes `nextName` and `prevName` with default values `"next"` and `"prev"`
    - for singly linked lists it includes `nextName` with default value `"next"`
  - `list` - a list of the same type
  - `node` - a node in the list, can be a pointer
  - `ptr` - a pointer in the list
  - `range` - a range in the list
  - `ptrRange` - a pointer range in the list
    - It is used with singly linked lists only.
  - `value` - a value or a value node
  - `values` - an iterable of values
  - `prev` - a previous node in the list
    - It is used with singly linked lists only to point to the next node.
- Complexity:
  - _O(1)_ - constant time
  - _O(n)_ - linear time on the length of the list
  - _O(k)_ - linear time on the number of nodes specified by an argument

# Generic inspection API

| Method                       | Description                                        | Complexity | List | SList |
| ---------------------------- | -------------------------------------------------- | :--------: | :--: | :---: |
| `constructor(options)`       | create a new list                                  |   _O(1)_   |  ✔   |   ✔   |
| `isNodeLike(node)`           | check if a node is compatible with this list       |   _O(1)_   |  ✔   |   ✔   |
| `isCompatible(list)`         | check if a list is compatible with this list       |   _O(1)_   |  ✔   |   ✔   |
| `isCompatibleNames(options)` | check if two lists have compatible link names      |   _O(1)_   |  ✔   |   ✔   |
| `isCompatiblePtr(ptr)`       | check if a pointer is compatible with this list    |   _O(1)_   |  ✔   |   ✔   |
| `isCompatibleRange(range)`   | check if a range is compatible with this list      |   _O(1)_   |  ✔   |   ✔   |
| `isEmpty`                    | check if the list is empty                         |   _O(1)_   |  ✔   |   ✔   |
| `isOne`                      | check if the list has only one node                |   _O(1)_   |  ✔   |   ✔   |
| `isOneOrEmpty`               | check if the list has only one node or it is empty |   _O(1)_   |  ✔   |   ✔   |
| `front`                      | get the first node                                 |   _O(1)_   |  ✔   |   ✔   |
| `back`                       | get the last node                                  |   _O(1)_   |  ✔   |   ✔   |
| `range`                      | get the range of the list                          |   _O(1)_   |  ✔   |   ✔   |
| `ptrRange`                   | get the pointer range of the list                  |   _O(1)_   |      |   ✔   |
| `getLength()`                | get the length of the list                         |   _O(n)_   |  ✔   |   ✔   |

# Helper methods API

| Method                     | Description                                | Complexity | List | SList |
| -------------------------- | ------------------------------------------ | :--------: | :--: | :---: |
| `adoptNode(node)`          | adopt a node                               |   _O(1)_   |  ✔   |   ✔   |
| `normalizeNode(node)`      | normalize a node                           |   _O(1)_   |  ✔   |   ✔   |
| `normalizeRange(range)`    | normalize a range                          |   _O(1)_   |  ✔   |   ✔   |
| `normalizePtrRange(range)` | normalize a pointer range                  |   _O(1)_   |      |   ✔   |
| `syncLast()`               | synchronize the reference of the last node |   _O(n)_   |      |   ✔   |

# Manipulation API

Both `List` and `SList` work with nodes, not values. All value-specific methods are aliased
to respective node-specific methods. If you want to work with lists as containers consider using
`ValueList`, `ValueSList` or similar value-based lists.

| Method                      | Description                             |  Complexity  | List | SList |
| --------------------------- | --------------------------------------- | :----------: | :--: | :---: |
| `frontPtr`                  | get the front pointer                   |    _O(1)_    |  ✔   |   ✔   |
| `backPtr`                   | get the back pointer                    |    _O(1)_    |  ✔   |       |
| `makePtr(node)`             | create a new pointer from a node        |    _O(1)_    |  ✔   |  ✔\*  |
| `pushFrontNode(node)`       | add a node to the front                 |    _O(1)_    |  ✔   |   ✔   |
| `pushBackNode(node)`        | add a node to the back                  |    _O(1)_    |  ✔   |   ✔   |
| `pushFront(value)`          | add a value to the front                |    _O(1)_    |  ✔   |   ✔   |
| `pushBack(value)`           | add a value to the back                 |    _O(1)_    |  ✔   |   ✔   |
| `popFrontNode()`            | remove and return the first node        |    _O(1)_    |  ✔   |   ✔   |
| `popBackNode()`             | remove and return the last node         |    _O(1)_    |  ✔   |   ✔   |
| `popFront()`                | remove and return the first value       |    _O(1)_    |  ✔   |   ✔   |
| `popBack()`                 | remove and return the last value        |    _O(1)_    |  ✔   |   ✔   |
| `appendFront(list)`         | add a list to the front                 |    _O(1)_    |  ✔   |   ✔   |
| `appendBack(list)`          | add a list to the back                  |    _O(1)_    |  ✔   |   ✔   |
| `moveToFront(node)`         | move a node to the front                |    _O(1)_    |  ✔   |  ✔\*  |
| `moveToBack(node)`          | move a node to the back                 |    _O(1)_    |  ✔   |  ✔\*  |
| `clear(drop)`               | clear the list                          |              |  ✔   |   ✔   |
| `clear(false)`              | clear the list                          |    _O(1)_    |  ✔   |   ✔   |
| `clear(true)`               | clear the list and isolate nodes        |    _O(n)_    |  ✔   |   ✔   |
| `removeNode(node)`          | remove a node                           |    _O(1)_    |  ✔   |  ✔\*  |
| `removeRange(range, drop)`  | remove a range                          |              |  ✔   |  ✔\*  |
| `removeRange(range, false)` | remove a range                          |    _O(1)_    |  ✔   |  ✔\*  |
| `removeRange(range, true)`  | remove a range and isolate nodes        |    _O(k)_    |  ✔   |  ✔\*  |
| `extractRange(range)`       | extract a range                         |    _O(1)_    |  ✔   |  ✔\*  |
| `extractBy(condition)`      | extract nodes by a condition            |    _O(n)_    |  ✔   |   ✔   |
| `reverse()`                 | reverse the list                        |    _O(n)_    |  ✔   |   ✔   |
| `sort(lessFn)`              | sort the list                           | _O(n log n)_ |  ✔   |   ✔   |
| `releaseRawList()`          | release the raw list                    |    _O(1)_    |  ✔   |   ✔   |
| `releaseAsPtrRange()`       | release the raw list as a pointer range |    _O(1)_    |      |   ✔   |

Some methods are aliases:

| Method             | Alias                 |
| ------------------ | --------------------- |
| `push(value)`      | `pushBack(value)`     |
| `pop()`            | `popFront()`          |
| `pushFront(value)` | `pushFrontNode(node)` |
| `pushBack(value)`  | `pushBackNode(node)`  |
| `popFront()`       | `popFrontNode()`      |
| `popBack()`        | `popBackNode()`       |
| `append(list)`     | `appendBack(list)`    |

`SList` implements some methods with a different signature (marked with an asterisk):

| List                       | SList                         |
| -------------------------- | ----------------------------- |
| `makePtr(node)`            | `makePtr(prev)`               |
| `moveToFront(node)`        | `moveToFront(ptr)`            |
| `moveToBack(node)`         | `moveToBack(ptr)`             |
| `removeNode(node)`         | `removeNode(ptr)`             |
| `removeRange(range, drop)` | `removeRange(ptrRange, drop)` |
| `extractRange(range)`      | `extractRange(ptrRange)`      |

# Iteration API

| Method                                | Description                    | Complexity | List | SList |
| ------------------------------------- | ------------------------------ | :--------: | :--: | :---: |
| `[Symbol.iterator]()`                 | get a default iterator         |   _O(1)_   |  ✔   |   ✔   |
| `getIterator(range = {})`             | get an iterator                |   _O(1)_   |  ✔   |   ✔   |
| `getValueIterator(range = {})`        | get a value iterator           |   _O(1)_   |  ✔   |   ✔   |
| `getNodeIterator(range = {})`         | get a node iterator            |   _O(1)_   |  ✔   |   ✔   |
| `getPtrIterator(range = {})`          | get a pointer iterator         |   _O(1)_   |  ✔   |   ✔   |
| `getReverseIterator(range = {})`      | get a reverse iterator         |   _O(1)_   |  ✔   |       |
| `getReverseValueIterator(range = {})` | get a reverse value iterator   |   _O(1)_   |  ✔   |       |
| `getReverseNodeIterator(range = {})`  | get a reverse node iterator    |   _O(1)_   |  ✔   |       |
| `getReversePtrIterator(range = {})`   | get a reverse pointer iterator |   _O(1)_   |  ✔   |       |

All complexities reflect the creation of an iterator. Obviously iterating over a range or the whole list
will be linear on a number of nodes.

Some methods are aliases:

| Method                      | Alias                           |
| --------------------------- | ------------------------------- |
| `getIterator(range)`        | `getNodeIterator(range)`        |
| `getReverseIterator(range)` | `getReverseNodeIterator(range)` |

# Meta helpers API

| Method                 | Description                                 | Complexity | List | SList |
| ---------------------- | ------------------------------------------- | :--------: | :--: | :---: |
| `clone()`              | clone the list                              |   _O(n)_   |  ✔   |   ✔   |
| `make()`               | make a new compatible list                  |   _O(1)_   |  ✔   |   ✔   |
| `makeFrom(values)`     | make a new compatible list from an iterable |   _O(n)_   |  ✔   |   ✔   |
| `makeFromRange(range)` | make a new compatible list from a range     |   _O(1)_   |  ✔   |   ✔   |

# Static helpers API

| Method                      | Description                           | Complexity | List | SList |
| --------------------------- | ------------------------------------- | :--------: | :--: | :---: |
| `from(values, options)`     | make a new list from an iterable      |   _O(n)_   |  ✔   |   ✔   |
| `fromRange(range, options)` | make a new list from a range          |   _O(1)_   |  ✔   |   ✔   |
| `fromExtList(extList)`      | make a new list from an external list |   _O(1)_   |  ✔   |   ✔   |
