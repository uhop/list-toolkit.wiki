Simple hosted singly linked lists are an important feature of the toolkit.
`SList` is used to link external objects in a list. It is possible
to have the same object as a member of several lists with non-intersecting link names.
In this scenario objects play role of nodes in the list and can be used to manipulate the list
directly, e.g., define ranges, iterate, add/remove nodes, etc.

A value list can be used as an ordered container for arbitrary values.

This document describes the classes and methods of the implementation of singly linked lists.
Make sure to familiarize yourself with the [Backgrounder](./Backgrounder) and
[Concepts: list API](./Concepts:-list-API) first. Facilities described here are built on top of the
[SLL: foundation](./SLL:-foundation) document.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - options object, which contains `nextName` link name with default value `"next"`.
  - `node` - a node object in the list
  - `head` - a node in the external list
  - `list` - a list object of the same type as the current list
  - `ptr` - a pointer to a node in the list
  - `range` - a range of nodes in the list
  - `nodeOrPtr` - a node or a pointer to a node
  - `value` - a value
  - `values` - an iterable that provides values
  - `iterator` - an [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator) instance or an object with an iterator/iterable protocol
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(n)_ - linear time proportional to the list size
  - _O(k)_ - linear time proportional to the list/range argument size

</details></p>

# [slist.js](https://github.com/uhop/list-toolkit/blob/master/src/slist.js)

This is a user-facing module. It exposes all exports from `slist/core.js` (see below)
and the `SList` class as the default export.

```js
import SList from 'list-toolkit/slist.js';
```

# [slist/core.js](https://github.com/uhop/list-toolkit/blob/master/src/slist/core.js)

This module contains the core implementation of the hosted singly linked list.

```js
import SList from 'list-toolkit/slist/core.js';
```

## Class `SList`

`SList` is based on [HeadNode](./SLL:-foundation#class-headnode),
which is based on [Node](./SLL:-foundation#class-node), and inherits all their properties and methods.

<p><details>
<summary><code>Node</code> reference</summary>

| Member                 | Return Value  | Description                        |  _O_   |
| ---------------------- | ------------- | ---------------------------------- | :----: |
| `constructor(options)` | `this`        | Creates a new node.                | _O(1)_ |
| `nextName`             | string/symbol | The name of the next link.         | _O(1)_ |
| `[nextName]`           | node          | The next node.                     | _O(1)_ |
| `isStandAlone()`       | boolean       | Checks if the node is stand-alone. | _O(1)_ |

</details></p>

<p><details>
<summary><code>HeadNode</code> reference</summary>

| Member                       | Return Value | Description                                                                    |  _O_   |
| ---------------------------- | ------------ | ------------------------------------------------------------------------------ | :----: |
| `last`                       | node         | The last node.                                                                 | _O(1)_ |
| `isNodeLike(node)`           | truthy/falsy | Checks if `node` is a node-like object.                                        | _O(1)_ |
| `isCompatibleNames(options)` | truthy/falsy | Checks if `options` have the same link names.                                  | _O(1)_ |
| `isCompatible(list)`         | truthy/falsy | Checks if `list` has the same link names.                                      | _O(1)_ |
| `isCompatiblePtr(ptr)`       | truthy/falsy | Checks if `ptr` has the same link names.                                       | _O(1)_ |
| `isCompatibleRange(range)`   | truthy/falsy | Checks if `range` has the same link names.                                     | _O(1)_ |
| `isEmpty`                    | truthy/falsy | Checks if the list is empty.                                                   | _O(1)_ |
| `isOne`                      | truthy/falsy | Checks if the list has only one node.                                          | _O(1)_ |
| `isOneOrEmpty`               | truthy/falsy | Checks if the list has only one node or empty.                                 | _O(1)_ |
| `head`                       | list         | The list itself.                                                               | _O(1)_ |
| `front`                      | node         | The first node.                                                                | _O(1)_ |
| `back`                       | node         | The last node.                                                                 | _O(1)_ |
| `range`                      | range        | The list range from the first to the last node or `null` if the list is empty. | _O(1)_ |
| `getLength()`                | number       | The number of nodes in the list.                                               | _O(n)_ |
| `adoptNode(nodeOrPtr)`       | node         | Adopt a node.                                                                  | _O(1)_ |
| `adoptValue(value)`          | node         | Adopt a value.                                                                 | _O(1)_ |
| `normalizeNode(nodeOrPtr)`   | node         | Normalize a node.                                                              | _O(1)_ |
| `normalizeRange(range)`      | range        | Normalize a range.                                                             | _O(1)_ |
| `syncLast()`                 | this         | Sync the last node.                                                            | _O(n)_ |

</details></p>

Pointer-related:

| Member                  | Return Value    | Description                                  |  _O_   |
| ----------------------- | --------------- | -------------------------------------------- | :----: |
| `frontPtr`              | ptr             | The pointer to the first node.               | _O(1)_ |
| `ptrRange`              | range or `null` | The range of the list.                       | _O(1)_ |
| `makePtr(node)`         | ptr             | Create a new pointer from the list's node.   | _O(1)_ |
| `makePtrFromPrev(prev)` | ptr             | Create a new pointer from the previous node. | _O(1)_ |

Push/pop:

| Member                     | Return Value | Description                                                           |  _O_   |
| -------------------------- | ------------ | --------------------------------------------------------------------- | :----: |
| `push(value)`              | ptr          | Alias of `pushFront(value)`.                                          | _O(1)_ |
| `pushFront(value)`         | ptr          | Add a value to the front of the list.                                 | _O(1)_ |
| `pushBack(value)`          | ptr          | Add a value to the back of the list.                                  | _O(1)_ |
| `pushFrontNode(nodeOrPtr)` | ptr          | Add a node to the front of the list.                                  | _O(1)_ |
| `pushBackNode(nodeOrPtr)`  | ptr          | Add a node to the back of the list.                                   | _O(1)_ |
| `pop()`                    | node         | Alias of `popFront()`.                                                | _O(1)_ |
| `popFront()`               | node         | Alias of `popFrontNode()`.                                            | _O(1)_ |
| `popFrontNode()`           | node         | Remove and return the first node or `undefined` if the list is empty. | _O(1)_ |

Append:

| Member              | Return Value | Description                          |  _O_   |
| ------------------- | ------------ | ------------------------------------ | :----: |
| `append(list)`      | ptr          | Alias of `appendBack(list)`.         | _O(1)_ |
| `appendFront(list)` | ptr          | Add a list to the front of the list. | _O(1)_ |
| `appendBack(list)`  | ptr          | Add a list to the back of the list.  | _O(1)_ |

Move a node:

| Member                   | Return Value | Description                           |  _O_   |
| ------------------------ | ------------ | ------------------------------------- | :----: |
| `moveToFront(nodeOrPtr)` | ptr          | Move a node to the front of the list. | _O(1)_ |
| `moveToBack(nodeOrPtr)`  | ptr          | Move a node to the back of the list.  | _O(1)_ |

Clear, remove, extract:

| Member                             | Return Value | Description                          |  _O_   |
| ---------------------------------- | ------------ | ------------------------------------ | :----: |
| `clear(drop = false)`              | `this`       | Clear the list.                      | _O(1)_ |
| `clear(drop = true)`               | `this`       | Clear the list and drop the nodes.   | _O(n)_ |
| `removeNode(nodeOrPtr)`            | node         | Remove a node.                       | _O(1)_ |
| `removeRange(range, drop = false)` | `this`       | Remove a range of nodes.             | _O(1)_ |
| `removeRange(range, drop = true)`  | `this`       | Remove and isolate a range of nodes. | _O(k)_ |
| `extractRange(range)`              | list         | Extract a range of nodes.            | _O(1)_ |
| `extractBy(condition)`             | list         | Extract nodes by a condition.        | _O(n)_ |

Specialized in-place algorithms:

| Member         | Return Value | Description       |       _O_        |
| -------------- | ------------ | ----------------- | :--------------: |
| `reverse()`    | `this`       | Reverse the list. |      _O(n)_      |
| `sort(lessFn)` | `this`       | Sort the list.    | _O(n _ log(n))\* |

Lists and ranges:

| Member                 | Return Value       | Description                                                                                   |  _O_   |
| ---------------------- | ------------------ | --------------------------------------------------------------------------------------------- | :----: |
| `releaseRawList()`     | node or `null`     | Release the list as a headless list and return its first node or `null` if the list is empty. | _O(1)_ |
| `releaseAsPtrRange()`  | ptrRange or `null` | Release the list as a pointer range or `null` if the list is empty.                           | _O(1)_ |
| `releaseNTList()`      | `{head, tail}`     | Release the list as a `null`-terminated list and return its head and tail.                    | _O(1)_ |
| `validateRange(range)` | boolean            | Validate a range.                                                                             | _O(1)_ |

Iterators:

| Member                   | Return Value | Description                                      |  _O_   |
| ------------------------ | ------------ | ------------------------------------------------ | :----: |
| `[Symbol.iterator]()`    | iterator     | the default node iterator for the whole list     | _O(1)_ |
| `getIterator(range)`     | iterator     | an alias of `getNodeIterator(range)`             | _O(1)_ |
| `getNodeIterator(range)` | iterator     | create a node iterator with an optional range    | _O(1)_ |
| `getPtrIterator(range)`  | iterator     | create a pointer iterator with an optional range | _O(1)_ |

Meta helpers:

| Member                 | Return Value | Description                                   |  _O_   |
| ---------------------- | ------------ | --------------------------------------------- | :----: |
| `make()`               | list         | create a compatible empty list                | _O(1)_ |
| `makeFrom(values)`     | list         | create a compatible list from an iterable     | _O(k)_ |
| `makeFromRange(range)` | list         | create a compatible list and append the range | _O(1)_ |

Static methods:

| Member                                  | Return Value | Description                                   |  _O_   |
| --------------------------------------- | ------------ | --------------------------------------------- | :----: |
| `SList.from(values, options)`           | list         | create a list from an iterable                | _O(k)_ |
| `SList.fromPtrRange(ptrRange, options)` | list         | create a list and append the range            | _O(1)_ |
| `SList.fromExtList(extList)`            | list         | create a compatible list from a circular list | _O(1)_ |

### Notes on properties and methods

All node-based methods do not copy nodes. All nodes are modified in-place to manipulate their
position in the list.

If a node was referenced by a pointer, it will continue to point to the node
but its `list` property will be set to the current list.

All push methods (`pushXXX()`) return a pointer to the inserted node.
All pop methods (`popXXX()`) return the removed node, which is stand-alone
(next/previous links point to itself). The same applies to `removeNode()`,
which is similar to pop methods but operates on the specified node.

All append methods (`appendXXX()`) return a pointer to the first node of the appended list.
The source lists are modified and will be empty.

Some removal methods (`clear()`, `removeRange()`) take an optional `drop` parameter,
which is `false` by default. If `drop` is `true`, the removed nodes will be dropped.
It means that all nodes will be removed and made stand-alone. It makes them directly
usable with compatible lists, but requires a linear time.

`releaseRawList()` is a helper method that removes the head node (making the list empty)
and returns the first node of a circular list. That list can be used by `ExtSList` later.
Additionally, it can be used by different libraries if necessary.

`releaseNTList()` is a helper method that removes the head node (making the list empty)
and returns the rest as a `null`-terminated list. The list is returned as the `{head, tail}` pair
with the first node as `head` and the last node as `tail`.

`validateRange()` is a helper method that checks if the range is compatible with the list
and does not include the head of the list.

`makeFromPtrRange()` is a helper method that creates a list and appends the range.
The range must be compatible with the list. The range will be removed from its source list
and moved to the new list.

`SList.fromExtList()` is a helper method that creates a compatible list from a circular list.
The source list will be cleared.

## Exports

`SList` is exported as `SList` and as the default export.

Its pointer class is exported as `Ptr` and it can be accessed as `SList.Ptr`.

# [value-slist.js](https://github.com/uhop/list-toolkit/blob/master/src/value-slist.js)

This is a user-facing module. It exposes all exports from `slist/value.js` (see below)
and the `ValueSList` class as the default export.

```js
import ValueSList from 'list-toolkit/value-slist.js';
```

# [slist/value.js](https://github.com/uhop/list-toolkit/blob/master/src/slist/value.js)

This module contains the implementation of the value-based version of `SList`.

```js
import ValueSList from 'list-toolkit/slist/value.js';
```

## Class `ValueSList`

Essentially, `ValueSList` is a subclass of `SList` that provides niceties for value-based lists.
On top of `SList`, `ValueSList` provides/overrides the following:

| Member                    | Return Value                                    | Description                                                                |  _O_   |
| ------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------- | :----: |
| `pop()`                   | value                                           | an alias of `popFront()`                                                   | _O(1)_ |
| `popFront()`              | value                                           | remove and return the first node value or `undefined` if the list is empty | _O(1)_ |
| `adoptValue(value)`       | node                                            | converts a value to a node                                                 | _O(1)_ |
| `[Symbol.iterator]()`     | iterator                                        | the default value iterator for the whole list                              | _O(1)_ |
| `getIterator(range)`      | iterator                                        | an alias of `getValueIterator(range)`                                      | _O(1)_ |
| `getValueIterator(range)` | iterator                                        | create a value iterator with an optional range                             | _O(1)_ |
| `clone()`                 | a copy of the list                              | _O(n)_                                                                     |
| `make()`                  | a new compatible empty list                     | _O(1)_                                                                     |
| `makeFrom(values)`        | a new compatible list with the specified values | _O(n)_                                                                     |

### Notes on properties and methods

`adoptValue()` is a helper method that converts a value to a node. Usually it creates a new node
using [ValueNode](./SLL:-foundation#class-valuenode). If the value is already a `ValueNode`
instance, it will try to reuse it, e.g., it should be stand-alone.

`clone()` creates new value nodes and appends them to the new list.

## Exports

`ValueSList` is exported as `ValueSList` and as the default export.
It exports `Ptr` the same way as `SList`. See details above.

Additionally, it exports `ValueNode` and it can be accessed as `ValueSList.ValueNode`.
