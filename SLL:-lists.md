Hosted singly linked lists. `SList` links external objects via a configurable next-link property; the same object can belong to multiple lists with non-overlapping link names. `ValueSList` wraps arbitrary values.

Prerequisites: [Backgrounder](./Backgrounder), [Concepts: list API](./Concepts:-list-API). Built on [SLL: foundation](./SLL:-foundation).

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

User-facing module. Re-exports everything from `slist/core.js`; default export is `SList`.

```js
import SList from 'list-toolkit/slist.js';
```

# [slist/core.js](https://github.com/uhop/list-toolkit/blob/master/src/slist/core.js)

Core implementation of the hosted singly linked list.

```js
import SList from 'list-toolkit/slist/core.js';
```

## Class `SList`

`SList` is based on [HeadNode](./SLL:-foundation#class-headnode),
which is based on [Node](./SLL:-foundation#class-node), and inherits all their properties and methods.

<p><details>
<summary><code>Node</code> reference</summary>

| Member                 | Return Value  | Description                                   |  _O_   |
| ---------------------- | ------------- | --------------------------------------------- | :----: |
| `constructor(options)` | `this`        | Creates a new node.                           | _O(1)_ |
| `nextName`             | string/symbol | The name of the next link.                    | _O(1)_ |
| `[nextName]`           | node          | The next node.                                | _O(1)_ |
| `isStandAlone`         | boolean       | Getter — `true` when the node is stand-alone. | _O(1)_ |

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

| Member                        | Return Value | Description                                                                                    |       _O_        |
| ----------------------------- | ------------ | ---------------------------------------------------------------------------------------------- | :--------------: |
| `reverse()`                   | `this`       | Reverse the list.                                                                              |      _O(n)_      |
| `sort(lessFn)`                | `this`       | Sort the list — stable natural merge sort, _O(n)_ on sorted input, _O(log n)_ auxiliary space. | _O(n _ log(n))\* |
| `insertSorted(value, lessFn)` | `Ptr`        | Insert a value into a sorted list at its position (after equal nodes).                         |      _O(n)_      |
| `mergeSorted(list, lessFn)`   | `this`       | Merge a sorted list into this sorted list; stable; drains the argument.                        |    _O(n + m)_    |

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

Nodes are modified in place — never copied. Existing pointers continue to reference the node; `list` is updated to the current list.

- `pushXXX()` — returns a pointer to the inserted node.
- `popXXX()` / `removeNode()` — returns the removed stand-alone node (next link points to itself).
- `appendXXX()` — returns a pointer to the first appended node; source list becomes empty.
- `clear()` / `removeRange()` — optional `drop` (default `false`); when `true`, removed nodes are made stand-alone.
- `releaseRawList()` — empties the list and returns the first node of the resulting headless circular list (usable by `ExtSList`).
- `releaseNTList()` — empties the list and returns `{head, tail}` of a null-terminated list.
- `validateRange(range)` — checks compatibility and ensures the range excludes the head.
- `makeFromRange(range)` — creates a new list by moving a node range from its source. Requires `range.list` (SLL has no back-pointer; the source list is walked to derive `prevFrom`).
- `SList.fromPtrRange(ptrRange, options)` — static counterpart that takes a pointer range; the Ptr's `prevNode` removes the need for a walk.
- `SList.fromRange(range, options)` — static counterpart that takes a node range with `range.list`.
- `SList.fromExtList(extList)` — creates a hosted list from a headless circular list; source is cleared. **By contract the result is rotated by one** — it starts at the headless list's `head.next` and the old head lands last: that is what makes the conversion _O(1)_ (an order-faithful copy would need an _O(n)_ walk to find the ring's back — use `getBack()` when order matters, as `ExtSList.sort()` does).

## Exports

`SList` is exported as `SList` and as the default export.

Its pointer class is exported as `Ptr` and it can be accessed as `SList.Ptr`.

# [value-slist.js](https://github.com/uhop/list-toolkit/blob/master/src/value-slist.js)

User-facing module. Re-exports everything from `slist/value.js`; default export is `ValueSList`.

```js
import ValueSList from 'list-toolkit/value-slist.js';
```

# [slist/value.js](https://github.com/uhop/list-toolkit/blob/master/src/slist/value.js)

Value-based version of `SList`.

```js
import ValueSList from 'list-toolkit/slist/value.js';
```

## Class `ValueSList`

Subclass of `SList` for value-based lists. Overrides/adds:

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

`adoptValue()` wraps a value in a new [ValueNode](./SLL:-foundation#class-valuenode). Reuses an existing `ValueNode` if stand-alone.

`clone()` creates new `ValueNode` copies.

## Exports

`ValueSList` is the default export. Also exports `Ptr` (same as `SList`) and `ValueNode` (accessible as `ValueSList.ValueNode`).
