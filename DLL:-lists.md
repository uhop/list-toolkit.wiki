Hosted doubly linked lists — the toolkit's main feature. `List` links external objects via configurable link properties; the same object can belong to multiple lists with non-overlapping link names. `ValueList` wraps arbitrary values.

Prerequisites: [Backgrounder](./Backgrounder), [Concepts: list API](./Concepts:-list-API). Built on [DLL: foundation](./DLL:-foundation).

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

# [list.js](https://github.com/uhop/list-toolkit/blob/master/src/list.js)

User-facing module. Re-exports everything from `list/core.js`; default export is `List`.

```js
import List from 'list-toolkit/list.js';
```

# [list/core.js](https://github.com/uhop/list-toolkit/blob/master/src/list/core.js)

Core implementation of the hosted doubly linked list.

```js
import List from 'list-toolkit/list/core.js';
```

## Class `List`

`List` is based on [HeadNode](./DLL:-foundation#class-headnode),
which is based on [Node](./DLL:-foundation#class-node), and inherits all their properties and methods.

<p><details>
<summary><code>Node</code> reference</summary>

| Member                 | Return Value  | Description                                   |  _O_   |
| ---------------------- | ------------- | --------------------------------------------- | :----: |
| `constructor(options)` | `this`        | Creates a new node.                           | _O(1)_ |
| `nextName`             | string/symbol | The name of the next link.                    | _O(1)_ |
| `prevName`             | string/symbol | The name of the previous link.                | _O(1)_ |
| `[nextName]`           | node          | The next node.                                | _O(1)_ |
| `[prevName]`           | node          | The previous node.                            | _O(1)_ |
| `isStandAlone`         | boolean       | Getter — `true` when the node is stand-alone. | _O(1)_ |

</details></p>

<p><details>
<summary><code>HeadNode</code> reference</summary>

| Member                       | Return Value | Description                                                                    |  _O_   |
| ---------------------------- | ------------ | ------------------------------------------------------------------------------ | :----: |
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

</details></p>

Pointer-related:

| Member                  | Return Value | Description                                  |  _O_   |
| ----------------------- | ------------ | -------------------------------------------- | :----: |
| `frontPtr`              | ptr          | The pointer to the first node.               | _O(1)_ |
| `backPtr`               | ptr          | The pointer to the last node.                | _O(1)_ |
| `makePtr(node)`         | ptr          | Create a new pointer from the list's node.   | _O(1)_ |
| `makePtrFromPrev(prev)` | ptr          | Create a new pointer from the previous node. | _O(1)_ |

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
| `popBack()`                | node         | Alias of `popBackNode()`.                                             | _O(1)_ |
| `popFrontNode()`           | node         | Remove and return the first node or `undefined` if the list is empty. | _O(1)_ |
| `popBackNode()`            | node         | Remove and return the last node or `undefined` if the list is empty.  | _O(1)_ |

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

| Member                 | Return Value   | Description                                                                |  _O_   |
| ---------------------- | -------------- | -------------------------------------------------------------------------- | :----: |
| `releaseRawList()`     | node           | Release the list as a headless list and return its first node.             | _O(1)_ |
| `releaseNTList()`      | `{head, tail}` | Release the list as a `null`-terminated list and return its head and tail. | _O(1)_ |
| `validateRange(range)` | boolean        | Validate a range.                                                          | _O(1)_ |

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

| Member                 | Return Value | Description                                   |  _O_   |
| ---------------------- | ------------ | --------------------------------------------- | :----: |
| `make()`               | list         | create a compatible empty list                | _O(1)_ |
| `makeFrom(values)`     | list         | create a compatible list from an iterable     | _O(k)_ |
| `makeFromRange(range)` | list         | create a compatible list and append the range | _O(1)_ |

Static methods:

| Member                           | Return Value | Description                                   |  _O_   |
| -------------------------------- | ------------ | --------------------------------------------- | :----: |
| `List.from(values, options)`     | list         | create a list from an iterable                | _O(k)_ |
| `List.fromRange(range, options)` | list         | create a list and append the range            | _O(1)_ |
| `List.fromExtList(extList)`      | list         | create a compatible list from a circular list | _O(1)_ |

### Notes on properties and methods

Nodes are modified in place — never copied. Existing pointers continue to reference the node; `list` is updated to the current list.

- `pushXXX()` — returns a pointer to the inserted node.
- `popXXX()` / `removeNode()` — returns the removed stand-alone node (links point to itself).
- `appendXXX()` — returns a pointer to the first appended node; source list becomes empty.
- `clear()` / `removeRange()` — optional `drop` (default `false`); when `true`, each removed node is made stand-alone (_O(n)_ or _O(k)_).
- `releaseRawList()` — empties the list and returns the first node of the resulting headless circular list (usable by `ExtList`).
- `releaseNTList()` — empties the list and returns `{head, tail}` of a null-terminated list.
- `validateRange(range)` — checks compatibility and ensures the range excludes the head.
- `makeFromRange(range)` — creates a new list by moving the range from its source.
- `List.fromExtList(extList)` — creates a hosted list from a headless circular list; source is cleared.

## Exports

`List` is exported as `List` and as the default export.

Its pointer class is exported as `Ptr` and it can be accessed as `List.Ptr`.

# [value-list.js](https://github.com/uhop/list-toolkit/blob/master/src/value-list.js)

User-facing module. Re-exports everything from `list/value.js`; default export is `ValueList`.

```js
import ValueList from 'list-toolkit/value-list.js';
```

# [list/value.js](https://github.com/uhop/list-toolkit/blob/master/src/list/value.js)

Value-based version of `List`.

```js
import ValueList from 'list-toolkit/list/value.js';
```

## Class `ValueList`

Subclass of `List` for value-based lists. Overrides/adds:

| Member                           | Return Value                                    | Description                                                                |  _O_   |
| -------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------- | :----: |
| `pop()`                          | value                                           | an alias of `popFront()`                                                   | _O(1)_ |
| `popFront()`                     | value                                           | remove and return the first node value or `undefined` if the list is empty | _O(1)_ |
| `popBack()`                      | value                                           | remove and return the last node value or `undefined` if the list is empty  | _O(1)_ |
| `adoptValue(value)`              | node                                            | converts a value to a node                                                 | _O(1)_ |
| `[Symbol.iterator]()`            | iterator                                        | the default value iterator for the whole list                              | _O(1)_ |
| `getIterator(range)`             | iterator                                        | an alias of `getValueIterator(range)`                                      | _O(1)_ |
| `getValueIterator(range)`        | iterator                                        | create a value iterator with an optional range                             | _O(1)_ |
| `getReverseIterator(range)`      | iterator                                        | an alias of `getReverseValueIterator(range)`                               | _O(1)_ |
| `getReverseValueIterator(range)` | iterator                                        | create a reverse value iterator with an optional range                     | _O(1)_ |
| `clone()`                        | a copy of the list                              | _O(n)_                                                                     |
| `make()`                         | a new compatible empty list                     | _O(1)_                                                                     |
| `makeFrom(values)`               | a new compatible list with the specified values | _O(n)_                                                                     |

### Notes on properties and methods

`adoptValue()` wraps a value in a new [ValueNode](./DLL:-foundation#class-valuenode). If the value is already a `ValueNode`, it reuses it (must be stand-alone).

`clone()` creates new `ValueNode` copies.

## Exports

`ValueList` is the default export. Also exports `Ptr` (same as `List`) and `ValueNode` (accessible as `ValueList.ValueNode`).
