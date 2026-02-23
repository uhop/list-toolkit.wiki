The external lists are used mostly to inspect and manipulate externally defined circular lists.
It is assumed that all external nodes are heterogeneous.

This document describes the implementation of external (headless) doubly linked lists.
Make sure to familiarize yourself with the [Backgrounder](./Backgrounder) and
[Concepts: list API](./Concepts:-list-API) first. Facilities that described here are built on top of the
[DLL: foundation](./DLL:-foundation) document.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - options object, which contains `nextName` and `prevName` link names with default values `"next"` and `"prev"`.
    - Only doubly linked lists use `prevName`.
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

# [ext-list.js](https://github.com/uhop/list-toolkit/blob/master/src/ext-list.js)

This is a user-facing module. It exposes all exports from `list/ext.js` (see below)
and the `ExtList` class as the default export.

```js
import ExtList from 'list-toolkit/ext-list.js';
```

# [list/ext.js](https://github.com/uhop/list-toolkit/blob/master/src/list/ext.js)

This module contains the core implementation of the external headless doubly linked list.

```js
import ExtList from 'list-toolkit/list/ext.js';
```

## Class `Ptr`

`Ptr` is a pointer to a node in a list. This class is used only by `ExtList`.
It is the minimal implementation of a pointer on top of [PtrBase](./DLL:-foundation#class-ptrbase).

<p><details>
<summary><code>PtrBase</code> reference</summary>

| Member                               | Return Value | Description                            |  _O_   |
| ------------------------------------ | ------------ | -------------------------------------- | :----: |
| `constructor(list, node, ListClass)` | `this`       | Create a new pointer to a node.        | _O(1)_ |
| `list`                               | list         | The list it belongs to.                | _O(1)_ |
| `node`                               | node         | The node it points to.                 | _O(1)_ |
| `nextNode`                           | node         | The next node.                         | _O(1)_ |
| `prevNode`                           | node         | The previous node.                     | _O(1)_ |
| `isPrevNodeValid()`                  | truthy/falsy | Checks if `prevNode` is valid.         | _O(1)_ |
| `next()`                             | `this`       | Move the pointer to the next node.     | _O(1)_ |
| `prev()`                             | `this`       | Move the pointer to the previous node. | _O(1)_ |

</details></p>

It inherits all properties and methods from `PtrBase` and implements the following methods:

| Member                    | Return Value | Description                     |  _O_   |
| ------------------------- | ------------ | ------------------------------- | :----: |
| `constructor(list, node)` | `this`       | Create a new pointer to a node. | _O(1)_ |
| `clone()`                 | `this`       | Clone the pointer.              | _O(1)_ |

## Class `ExtList`

`ExtList` is based on [ExtListBase](./DLL:-foundation#class-extlistbase)
and inherits all their properties and methods.

<p><details>
<summary><code>ExtListBase</code> reference</summary>

| Member                       | Return Value    | Description                                                    |  _O_   |
| ---------------------------- | --------------- | -------------------------------------------------------------- | :----: |
| `constructor(head, options)` | `this`          | Create a new listing optionally pointing to an external list.  | _O(1)_ |
| `nextName`                   | string/symbol   | The name of the next property.                                 | _O(1)_ |
| `prevName`                   | string/symbol   | The name of the previous property.                             | _O(1)_ |
| `head`                       | node            | The external list it points to or `null` if the list is empty. | _O(1)_ |
| `isNodeLike(node)`           | truthy/falsy    | Checks if `node` is a node-like object.                        | _O(1)_ |
| `isCompatibleNames(options)` | truthy/falsy    | Checks if `options` have the same link names.                  | _O(1)_ |
| `isCompatible(list)`         | truthy/falsy    | Checks if `list` is compatible with the list.                  | _O(1)_ |
| `isCompatiblePtr(ptr)`       | truthy/falsy    | Checks if `ptr` is compatible with the list.                   | _O(1)_ |
| `isCompatibleRange(range)`   | truthy/falsy    | Checks if `range` has the same link names.                     | _O(1)_ |
| `isEmpty`                    | truthy/falsy    | Checks if the list is empty.                                   | _O(1)_ |
| `isOne`                      | truthy/falsy    | Checks if the list has only one node.                          | _O(1)_ |
| `isOneOrEmpty`               | truthy/falsy    | Checks if the list has only one node or empty.                 | _O(1)_ |
| `front`                      | node            | The first node or `null` if the list is empty.                 | _O(1)_ |
| `back`                       | node            | The last node or `null` if the list is empty.                  | _O(1)_ |
| `range`                      | range           | The range of the list or `null` if the list is empty.          | _O(1)_ |
| `getLength()`                | number          | The length of the list or `0` if the list is empty.            | _O(n)_ |
| `adoptNode(nodeOrPtr)`       | node            | Adopt a node.                                                  | _O(1)_ |
| `adoptValue(value)`          | node            | Adopt a value.                                                 | _O(1)_ |
| `normalizeNode(nodeOrPtr)`   | node            | Normalize a node.                                              | _O(1)_ |
| `normalizeRange(range)`      | range           | Normalize a range.                                             | _O(1)_ |
| `attach(head)`               | previous `head` | Attach the list to an external list.                           | _O(1)_ |
| `detach()`                   | previous `head` | Detach the list from the external list and make it empty.      | _O(1)_ |
| `next()`                     | `this`          | Move the pointer to the next node.                             | _O(1)_ |
| `prev()`                     | `this`          | Move the pointer to the previous node.                         | _O(1)_ |

</details></p>

Pointer-related:

| Member                  | Return Value | Description                                  |  _O_   |
| ----------------------- | ------------ | -------------------------------------------- | :----: |
| `makePtr(node)`         | ptr          | Create a new pointer from the list's node.   | _O(1)_ |
| `makePtrFromPrev(prev)` | ptr          | Create a new pointer from its previous node. | _O(1)_ |

Remove nodes:

| Member                  | Return Value     | Description                               |  _O_   |
| ----------------------- | ---------------- | ----------------------------------------- | :----: |
| `removeCurrent()`       | `this` or `null` | Remove the current node and move forward. | _O(1)_ |
| `removeNode(nodeOrPtr)` | `this` or `null` | Remove a node.                            | _O(1)_ |
| `removeBefore()`        | `this` or `null` | An alias for `removeNodeBefore()`.        | _O(1)_ |
| `removeNodeBefore()`    | `this` or `null` | Remove a node before the current one.     | _O(1)_ |
| `removeAfter()`         | `this` or `null` | An alias for `removeNodeAfter()`.         | _O(1)_ |
| `removeNodeAfter()`     | `this` or `null` | Remove a node after the current one.      | _O(1)_ |

Additions and insertions:

| Member                | Return Value  | Description                                   |  _O_   |
| --------------------- | ------------- | --------------------------------------------- | :----: |
| `addBefore(value)`    | ptr           | Add a new value node before the current node. | _O(1)_ |
| `addNodeBefore(node)` | ptr           | Add a new node before the current node.       | _O(1)_ |
| `add(value)`          | ptr           | An alias for `addAfter()`.                    | _O(1)_ |
| `addAfter(value)`     | ptr           | Add a new value node after the current node.  | _O(1)_ |
| `addNodeAfter(node)`  | ptr           | Add a new node after the current node.        | _O(1)_ |
| `insertBefore(list)`  | ptr or `null` | Insert a list before the current node.        | _O(1)_ |
| `insertAfter(list)`   | ptr or `null` | Insert a list after the current node.         | _O(1)_ |

Move a node:

| Member                  | Return Value | Description                         |  _O_   |
| ----------------------- | ------------ | ----------------------------------- | :----: |
| `moveBefore(nodeOrPtr)` | ptr          | Move a node before the current one. | _O(1)_ |
| `moveAfter(nodeOrPtr)`  | ptr          | Move a node after the current one.  | _O(1)_ |

Clear, remove, extract:

| Member                             | Return Value | Description                          |  _O_   |
| ---------------------------------- | ------------ | ------------------------------------ | :----: |
| `clear(drop = false)`              | `this`       | Clear the list.                      | _O(1)_ |
| `clear(drop = true)`               | `this`       | Clear the list and drop the nodes.   | _O(n)_ |
| `removeRange(range, drop = false)` | `this`       | Remove a range of nodes.             | _O(1)_ |
| `removeRange(range, drop = true)`  | `this`       | Remove and isolate a range of nodes. | _O(k)_ |
| `extractRange(range)`              | list         | Extract a range of nodes.            | _O(1)_ |
| `extractBy(condition)`             | list         | Extract nodes by a condition.        | _O(n)_ |

Specialized in-place algorithms:

| Member         | Return Value | Description       |       _O_        |
| -------------- | ------------ | ----------------- | :--------------: |
| `reverse()`    | `this`       | Reverse the list. |      _O(n)_      |
| `sort(lessFn)` | `this`       | Sort the list.    | _O(n _ log(n))\* |

Iterators:

| Member                          | Return Value | Description                                              |  _O_   |
| ------------------------------- | ------------ | -------------------------------------------------------- | :----: |
| `[Symbol.iterator]()`           | iterator     | the default node iterator for the whole list             | _O(1)_ |
| `getIterator(range)`            | iterator     | an alias of `getNodeIterator(range)`                     | _O(1)_ |
| `getNodeIterator(range)`        | iterator     | create a node iterator with an optional range            | _O(1)_ |
| `getPtrIterator(range)`         | iterator     | create a pointer iterator with an optional range         | _O(1)_ |
| `getReverseIterator(range)`     | iterator     | an alias of `getReverseNodeIterator(range)`              | _O(1)_ |
| `getReverseNodeIterator(range)` | iterator     | create a reverse node iterator with an optional range    | _O(1)_ |
| `getReversePtrIterator(range)`  | iterator     | create a reverse pointer iterator with an optional range | _O(1)_ |

Meta helpers:

| Member             | Return Value | Description                               |  _O_   |
| ------------------ | ------------ | ----------------------------------------- | :----: |
| `clone()`          | list         | clone the list                            | _O(1)_ |
| `make()`           | list         | create a compatible empty list            | _O(1)_ |
| `makeFrom(values)` | list         | create a compatible list from an iterable | _O(k)_ |

Static methods:

| Member                          | Return Value | Description                    |  _O_   |
| ------------------------------- | ------------ | ------------------------------ | :----: |
| `ExtList.from(values, options)` | list         | create a list from an iterable | _O(k)_ |

### Notes on properties and methods

All node-based methods do not copy nodes. All nodes are modified in-place to manipulate their
position in the list.

If a node was referenced by a pointer, it will continue to point to the node
but its `list` property will be set to the current list.

All "add" methods (`addXXX()`) return a pointer to the inserted node.
All "remove" methods (`removeXXX()`) return the removed node, which is stand-alone
(next/previous links point to itself).

All insert methods (`insertXXX()`) return a pointer to the first node of the inserted list.
The source lists are modified and will be empty.

Some removal methods (`clear()`, `removeRange()`) take an optional `drop` parameter,
which is `false` by default. If `drop` is `true`, the removed nodes will be dropped.
It means that all nodes will be removed and made stand-alone. It makes them directly
usable with compatible lists, but requires a linear time.

`clone()` creates a new `ExtList` object with the same `head`. It does not copy any nodes.

## Exports

`ExtList` is exported as `ExtList` and as the default export.

Its pointer class is exported as `Ptr` and assigned as a static property, which can be accessed
as `ExtList.Ptr`.

# [ext-value-list.js](https://github.com/uhop/list-toolkit/blob/master/src/ext-value-list.js)

This is a user-facing module. It exposes all exports from `list/ext-value.js` (see below)
and the `ExtValueList` class as the default export.

```js
import ExtValueList from 'list-toolkit/ext-value-list.js';
```

# [list/ext-value.js](https://github.com/uhop/list-toolkit/blob/master/src/list/ext-value.js)

This module contains the implementation of the value-based version of `ExtList`.

```js
import ExtValueList from 'list-toolkit/list/ext-value.js';
```

## Class `ExtValueList`

Essentially, `ExtValueList` is a subclass of `ExtList` that provides niceties for value-based lists.
On top of `ExtList`, `ExtValueList` provides/overrides the following:

| Member                               | Return Value | Description                                            |  _O_   |
| ------------------------------------ | ------------ | ------------------------------------------------------ | :----: |
| `adoptValue(value)`                  | node         | create a node from a value                             | _O(1)_ |
| `[Symbol.iterator]()`                | iterator     | the default value iterator for the whole list          | _O(1)_ |
| `getIterator(range)`                 | iterator     | an alias of `getValueIterator(range)`                  | _O(1)_ |
| `getValueIterator(range)`            | iterator     | create a value iterator with an optional range         | _O(1)_ |
| `getReverseIterator(range)`          | iterator     | an alias of `getReverseValueIterator(range)`           | _O(1)_ |
| `getReverseValueIterator(range)`     | iterator     | create a reverse value iterator with an optional range | _O(1)_ |
| `clone()`                            | list         | clone the list                                         | _O(1)_ |
| `make()`                             | list         | create a compatible empty list                         | _O(1)_ |
| `makeFrom(values)`                   | list         | create a compatible list from an iterable              | _O(k)_ |
| `ExtValueList.from(values, options)` | list         | create a list from an iterable                         | _O(k)_ |

## Notes on properties and methods

`adoptValue()` is a helper method that converts a value to a node. Usually it creates a new node
using [ValueNode](./DLL:-foundation#class-valuenode). If the value is already a `ValueNode`
instance, it will try to reuse it, e.g., it should be stand-alone.

`clone()` creates a new `ExtList` object with the same `head`. It does not copy any nodes. Use `makeFrom(list)` if want to duplicate value nodes.

## Exports

`ExtValueList` is exported as `ExtValueList` and as the default export.
It exports `Ptr` the same way as `ExtList`. See details above.
