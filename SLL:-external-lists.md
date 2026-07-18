External (headless) singly linked lists for inspecting and manipulating externally defined circular lists.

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

# [ext-slist.js](https://github.com/uhop/list-toolkit/blob/master/src/ext-slist.js)

User-facing module. Re-exports everything from `slist/ext.js`; default export is `ExtSList`.

```js
import ExtSList from 'list-toolkit/ext-slist.js';
```

# [slist/ext.js](https://github.com/uhop/list-toolkit/blob/master/src/slist/ext.js)

Core implementation of the external headless singly linked list.

```js
import ExtSList from 'list-toolkit/slist/ext.js';
```

## Class `Ptr`

Minimal pointer for `ExtSList`, built on [PtrBase](./SLL:-foundation#class-ptrbase).

<p><details>
<summary><code>PtrBase</code> reference</summary>

| Member                                     | Return Value | Description                            |  _O_   |
| ------------------------------------------ | ------------ | -------------------------------------- | :----: |
| `constructor(list, node, prev, ListClass)` | `this`       | Create a new pointer to a node.        | _O(1)_ |
| `list`                                     | list         | The list it belongs to.                | _O(1)_ |
| `node`                                     | node         | The node it points to.                 | _O(1)_ |
| `nextNode`                                 | node         | The next node.                         | _O(1)_ |
| `prevNode`                                 | node         | The previous node.                     | _O(1)_ |
| `isPrevNodeValid()`                        | truthy/falsy | Checks if `prevNode` is valid.         | _O(1)_ |
| `next()`                                   | `this`       | Move the pointer to the next node.     | _O(1)_ |
| `prev()`                                   | `this`       | Move the pointer to the previous node. | _O(1)_ |
| `syncPrev()`                               | `this`       | Sync the previous node.                | _O(n)_ |

</details></p>

Adds:

| Member                    | Return Value | Description                     |  _O_   |
| ------------------------- | ------------ | ------------------------------- | :----: |
| `constructor(list, node)` | `this`       | Create a new pointer to a node. | _O(1)_ |
| `clone()`                 | `this`       | Clone the pointer.              | _O(1)_ |

## Class `ExtSList`

Based on [ExtListBase](./SLL:-foundation#class-extlistbase); inherits all its properties and methods.

<p><details>
<summary><code>ExtListBase</code> reference</summary>

| Member                       | Return Value    | Description                                                    |  _O_   |
| ---------------------------- | --------------- | -------------------------------------------------------------- | :----: |
| `constructor(head, options)` | `this`          | Create a new listing optionally pointing to an external list.  | _O(1)_ |
| `nextName`                   | string/symbol   | The name of the next property.                                 | _O(1)_ |
| `head`                       | node or `null`  | The external list it points to or `null` if the list is empty. | _O(1)_ |
| `isNodeLike(node)`           | truthy/falsy    | Checks if `node` is a node-like object.                        | _O(1)_ |
| `isCompatibleNames(options)` | truthy/falsy    | Checks if `options` have the same link names.                  | _O(1)_ |
| `isCompatible(list)`         | truthy/falsy    | Checks if `list` is compatible with the list.                  | _O(1)_ |
| `isCompatiblePtr(ptr)`       | truthy/falsy    | Checks if `ptr` is compatible with the list.                   | _O(1)_ |
| `isCompatibleRange(range)`   | truthy/falsy    | Checks if `range` has the same link names.                     | _O(1)_ |
| `isEmpty`                    | truthy/falsy    | Checks if the list is empty.                                   | _O(1)_ |
| `isOne`                      | truthy/falsy    | Checks if the list has only one node.                          | _O(1)_ |
| `isOneOrEmpty`               | truthy/falsy    | Checks if the list has only one node or empty.                 | _O(1)_ |
| `front`                      | node            | The first node or `null` if the list is empty.                 | _O(1)_ |
| `range`                      | range           | The range of the list or `null` if the list is empty.          | _O(1)_ |
| `getLength()`                | number          | The length of the list or `0` if the list is empty.            | _O(n)_ |
| `getBack()`                  | node            | The last node or `null` if the list is empty.                  | _O(n)_ |
| `adoptNode(nodeOrPtr)`       | node            | Adopt a node.                                                  | _O(1)_ |
| `adoptValue(value)`          | node            | Adopt a value.                                                 | _O(1)_ |
| `normalizeNode(nodeOrPtr)`   | node            | Normalize a node.                                              | _O(1)_ |
| `normalizeRange(range)`      | range           | Normalize a range.                                             | _O(1)_ |
| `attach(head)`               | previous `head` | Attach the list to an external list.                           | _O(1)_ |
| `detach()`                   | previous `head` | Detach the list from the external list and make it empty.      | _O(1)_ |
| `next()`                     | `this`          | Move the pointer to the next node.                             | _O(1)_ |

</details></p>

Pointer-related:

| Member                  | Return Value | Description                                           |  _O_   |
| ----------------------- | ------------ | ----------------------------------------------------- | :----: |
| `ptrRange`              | range        | The range of the list or `null` if the list is empty. | _O(1)_ |
| `makePtr(node)`         | ptr          | Create a new pointer from the list's node.            | _O(1)_ |
| `makePtrFromPrev(prev)` | ptr          | Create a new pointer from its previous node.          | _O(1)_ |

Remove nodes:

| Member              | Return Value   | Description                          |  _O_   |
| ------------------- | -------------- | ------------------------------------ | :----: |
| `removeNode(ptr)`   | node or `null` | Remove a node.                       | _O(1)_ |
| `removeAfter()`     | node or `null` | An alias for `removeNodeAfter()`.    | _O(1)_ |
| `removeNodeAfter()` | node or `null` | Remove a node after the current one. | _O(1)_ |

Additions and insertions:

| Member               | Return Value  | Description                                  |  _O_   |
| -------------------- | ------------- | -------------------------------------------- | :----: |
| `add(value)`         | ptr           | An alias for `addAfter()`.                   | _O(1)_ |
| `addAfter(value)`    | ptr           | Add a new value node after the current node. | _O(1)_ |
| `addNodeAfter(node)` | ptr           | Add a new node after the current node.       | _O(1)_ |
| `insertAfter(list)`  | ptr or `null` | Insert a list after the current node.        | _O(1)_ |

Move a node:

| Member           | Return Value | Description                        |  _O_   |
| ---------------- | ------------ | ---------------------------------- | :----: |
| `moveAfter(ptr)` | ptr          | Move a node after the current one. | _O(1)_ |

Clear, remove, extract:

| Member                                | Return Value | Description                          |  _O_   |
| ------------------------------------- | ------------ | ------------------------------------ | :----: |
| `clear(drop = false)`                 | `this`       | Clear the list.                      | _O(1)_ |
| `clear(drop = true)`                  | `this`       | Clear the list and drop the nodes.   | _O(n)_ |
| `removeRange(ptrRange, drop = false)` | `this`       | Remove a range of nodes.             | _O(1)_ |
| `removeRange(ptrRange, drop = true)`  | `this`       | Remove and isolate a range of nodes. | _O(k)_ |
| `extractRange(ptrRange)`              | list         | Extract a range of nodes.            | _O(1)_ |
| `extractBy(condition)`                | list         | Extract nodes by a condition.        | _O(n)_ |

Specialized in-place algorithms:

| Member         | Return Value | Description                                                                                    |       _O_        |
| -------------- | ------------ | ---------------------------------------------------------------------------------------------- | :--------------: |
| `reverse()`    | `this`       | Reverse the list.                                                                              |      _O(n)_      |
| `sort(lessFn)` | `this`       | Sort the list — stable natural merge sort, _O(n)_ on sorted input, _O(log n)_ auxiliary space. | _O(n _ log(n))\* |

Iterators:

| Member                   | Return Value | Description                                      |  _O_   |
| ------------------------ | ------------ | ------------------------------------------------ | :----: |
| `[Symbol.iterator]()`    | iterator     | the default node iterator for the whole list     | _O(1)_ |
| `getIterator(range)`     | iterator     | an alias of `getNodeIterator(range)`             | _O(1)_ |
| `getNodeIterator(range)` | iterator     | create a node iterator with an optional range    | _O(1)_ |
| `getPtrIterator(range)`  | iterator     | create a pointer iterator with an optional range | _O(1)_ |

Meta helpers:

| Member             | Return Value | Description                               |  _O_   |
| ------------------ | ------------ | ----------------------------------------- | :----: |
| `clone()`          | list         | clone the list                            | _O(1)_ |
| `make()`           | list         | create a compatible empty list            | _O(1)_ |
| `makeFrom(values)` | list         | create a compatible list from an iterable | _O(k)_ |

Static methods:

| Member                           | Return Value | Description                    |  _O_   |
| -------------------------------- | ------------ | ------------------------------ | :----: |
| `ExtSList.from(values, options)` | list         | create a list from an iterable | _O(k)_ |

### Notes on properties and methods

Nodes are modified in place — never copied. Pointers remain valid; `list` is updated.

Unlike `ExtList`, `ExtSList` methods accept **pointers** (not bare nodes) because the previous node is required. Ensure `isPrevNodeValid()` is `true` before calling. Pointer ranges must also have a valid `prevNode` on the `from` pointer.

- `addXXX()` — returns a pointer to the inserted node.
- `removeXXX()` — returns the removed stand-alone node.
- `insertXXX()` — returns a pointer to the first inserted node; source list becomes empty.
- `clear()` / `removeRange()` — optional `drop` (default `false`); when `true`, removed nodes are made stand-alone.
- `clone()` — new `ExtSList` sharing the same `head` (no node copying).

## Exports

`ExtSList` is the default export. `Ptr` is also exported and accessible as `ExtSList.Ptr`.

# [ext-value-slist.js](https://github.com/uhop/list-toolkit/blob/master/src/ext-value-slist.js)

User-facing module. Re-exports everything from `slist/ext-value.js`; default export is `ExtValueSList`.

```js
import ExtValueSList from 'list-toolkit/ext-value-slist.js';
```

# [slist/ext-value.js](https://github.com/uhop/list-toolkit/blob/master/src/slist/ext-value.js)

Value-based version of `ExtSList`.

```js
import ExtValueSList from 'list-toolkit/slist/ext-value.js';
```

## Class `ExtValueSList`

Subclass of `ExtSList` for value-based lists. Overrides/adds:

| Member                                | Return Value | Description                                    |  _O_   |
| ------------------------------------- | ------------ | ---------------------------------------------- | :----: |
| `adoptValue(value)`                   | node         | create a node from a value                     | _O(1)_ |
| `[Symbol.iterator]()`                 | iterator     | the default value iterator for the whole list  | _O(1)_ |
| `getIterator(range)`                  | iterator     | an alias of `getValueIterator(range)`          | _O(1)_ |
| `getValueIterator(range)`             | iterator     | create a value iterator with an optional range | _O(1)_ |
| `clone()`                             | list         | clone the list                                 | _O(1)_ |
| `make()`                              | list         | create a compatible empty list                 | _O(1)_ |
| `makeFrom(values)`                    | list         | create a compatible list from an iterable      | _O(k)_ |
| `ExtValueSList.from(values, options)` | list         | create a list from an iterable                 | _O(k)_ |

## Notes on properties and methods

`adoptValue()` wraps a value in a new [ValueNode](./SLL:-foundation#class-valuenode). Reuses an existing `ValueNode` if stand-alone.

`clone()` shares the same `head` (no node copying). Use `makeFrom(list)` to duplicate value nodes.

## Exports

`ExtValueSList` is the default export. Also exports `Ptr` (same as `ExtSList`).
