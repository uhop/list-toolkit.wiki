Foundational classes for doubly linked lists.
Prerequisites: [Backgrounder](./Backgrounder), [Concepts: list API](./Concepts:-list-API).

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

# [list/nodes.js](https://github.com/uhop/list-toolkit/blob/master/src/list/nodes.js)

Include:

```js
import {HeadNode} from 'list-toolkit/list/nodes.js';
```

## Stand-alone functions

| Function                           | Return Value | Description                                                   |  _O_   |
| ---------------------------------- | ------------ | ------------------------------------------------------------- | :----: |
| `isNodeLike(options, node)`        | truthy/falsy | Checks if `node` is a node-like object.                       | _O(1)_ |
| `isStandAlone(options, node)`      | truthy/falsy | Checks if `node` is a stand-alone node.                       | _O(1)_ |
| `isCompatible(options1, options2)` | truthy/falsy | Checks if `options1` and `options2` have the same link names. | _O(1)_ |

## Class `Node`

Foundation for doubly linked list nodes.

| Member                 | Return Value  | Description                                   |  _O_   |
| ---------------------- | ------------- | --------------------------------------------- | :----: |
| `constructor(options)` | `this`        | Creates a new node.                           | _O(1)_ |
| `nextName`             | string/symbol | The name of the next link.                    | _O(1)_ |
| `prevName`             | string/symbol | The name of the previous link.                | _O(1)_ |
| `[nextName]`           | node          | The next node.                                | _O(1)_ |
| `[prevName]`           | node          | The previous node.                            | _O(1)_ |
| `isStandAlone`         | boolean       | Getter — `true` when the node is stand-alone. | _O(1)_ |

The constructor creates a stand-alone node (both links point to itself).

## Class `HeadNode`

Sentinel head node hosting the list. Extends `Node`; used as the base for doubly linked lists.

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

`adoptNode()` dereferences pointers, checks compatibility, and creates missing link properties on raw objects. Throws if the argument cannot be used as a node. `adoptValue()` is an alias (nodes are values in node-based lists).

`normalizeNode()` dereferences pointers and validates compatibility. `normalizeRange()` does the same for ranges, returning normalized node references.

## Class `ValueNode`

Value node for value-based lists. Extends `Node`.

| Member                        | Return Value | Description                           |  _O_   |
| ----------------------------- | ------------ | ------------------------------------- | :----: |
| `constructor(value, options)` | `this`       | Create a new value node with `value`. | _O(1)_ |
| `value`                       | any          | The value of the node.                | _O(1)_ |

`value` is read-write.

## Class `PtrBase`

Base pointer to a doubly linked node.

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

`isPrevNodeValid()` is always `true` for doubly linked lists.

## Class `ExtListBase`

Pointer-like base for external (headless) doubly linked lists. API mirrors `HeadNode` where applicable.

| Member                       | Return Value    | Description                                                    |  _O_   |
| ---------------------------- | --------------- | -------------------------------------------------------------- | :----: |
| `constructor(head, options)` | `this`          | Create a new listing optionally pointing to an external list.  | _O(1)_ |
| `nextName`                   | string/symbol   | The name of the next property.                                 | _O(1)_ |
| `prevName`                   | string/symbol   | The name of the previous property.                             | _O(1)_ |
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

`head` is `null` when empty. Constructor without arguments creates an empty list with defaults.

`attach(null)` and `detach()` are equivalent. `next()`/`prev()` are no-ops on empty lists.
