This document describes the foundational classes and methods of the implementation of singly linked lists.
Make sure to familiarize yourself with the [Backgrounder](./Backgrounder) and
[Concepts: list API](./Concepts:-list-API) first.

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

# [slist/nodes.js](https://github.com/uhop/list-toolkit/blob/master/src/slist/nodes.js)

Include:

```js
import {HeadNode} from 'list-toolkit/slist/nodes.js';
```

## Stand-alone functions

| Function                           | Return Value | Description                                                   |  _O_   |
| ---------------------------------- | ------------ | ------------------------------------------------------------- | :----: |
| `isNodeLike(options, node)`        | truthy/falsy | Checks if `node` is a node-like object.                       | _O(1)_ |
| `isStandAlone(options, node)`      | truthy/falsy | Checks if `node` is a stand-alone node.                       | _O(1)_ |
| `isCompatible(options1, options2)` | truthy/falsy | Checks if `options1` and `options2` have the same link names. | _O(1)_ |

## Class `Node`

This class serves as a foundation for utility nodes for singly linked lists.

| Member                 | Return Value  | Description                        |  _O_   |
| ---------------------- | ------------- | ---------------------------------- | :----: |
| `constructor(options)` | `this`        | Creates a new node.                | _O(1)_ |
| `nextName`             | string/symbol | The name of the next link.         | _O(1)_ |
| `[nextName]`           | node          | The next node.                     | _O(1)_ |
| `isStandAlone()`       | boolean       | Checks if the node is stand-alone. | _O(1)_ |

The constructor creates a stand-alone node, which points to itself as the next one.

## Class `HeadNode`

This class represent a head node of the list. Basically it hosts the list itself.
It extends `Node` described above and inherits all its methods and properties.
This class is used as the base for singly linked lists.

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

`adoptNode()` is used to verify and transform a node before including it in the list.

If `adoptNode()` receives a pointer to a node, it dereferences it. The node is checked for compatibility
with the list. If it has no required links, it is assumed to be a raw object and the necessary links
are created. If it already has the required links, and it is a stand-alone node, it is returned.
If an argument cannot be used as a node, an error is thrown.

`adoptValue()` is an alias of `adoptNode()` because nodes are values for node-based lists.

`normalizeNode()` dereferences a possible pointer, checks a node for compatibility with the list
and returns the normalized node. If the node is not compatible, an error is thrown.

`normalizeRange()` dereferences possible pointers and checks range for compatibility with the list.
If the range is not compatible, an error is thrown. The returned range is normalized to nodes.

## Class `ValueNode`

This class represents a value node used by value-based lists. It extends `Node` described above and
inherits all its methods and properties.

| Member                        | Return Value | Description                           |  _O_   |
| ----------------------------- | ------------ | ------------------------------------- | :----: |
| `constructor(value, options)` | `this`       | Create a new value node with `value`. | _O(1)_ |
| `value`                       | any          | The value of the node.                | _O(1)_ |

The `value` property can be modified by a user.

## Class `PtrBase`

This class represents a basic pointer to a node in the list. It is used as a base for
pointers to singly linked nodes.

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

If `prevNode`'s next node is not `node`, then some operations are not possible.
`isPrevNodeValid()` can be used to check if `prevNode` is valid. If it is not,
it can be synced (after all it is a circular list), but this operation can be slow.

`isPrevNodeValid()` can modify `prevNode` to make it valid if it is trivial to do so.

`prev()` works only if `prevNode` is valid. Otherwise it will throw an error. After
calling `prev()` successfully once, `prevNode` is likely to be invalid. Do not count
on an efficient reverse traversal of a singly linked list with `prev()` method. If you
need to traverse the list in reverse order, use a doubly linked list.

It is possible to set a correct `prevNode` by calling `syncPrev()`, but it is not recommended
because it can be slow (_O(n)_).

## Class `ExtListBase`

This list points to a node of an external list. It is a pointer-like object. It is used as a base
to represent external singly linked lists. Many methods are the same as in `HeadNode` described above.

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

If the list is empty, `head` is `null`. If the list has only one node, `head` is the node.

The constructor without parameters is used to create an empty list with the default options.

The `attach()` method can accept `null` to detach the list from the external list. Its only parameter
is `null` by default. Essentially `attach()` is the same as `attach(null)` and they both are
equivalent to `detach()`.

`next()` does nothing for empty lists.
