Pointers point to nodes and provide some operations using their node as an anchor point.
Singly linked list pointers are very important because they can track a previous node
required for many _O(1)_ operations.

This document describes the foundational classes and methods of the implementation of singly linked lists.
Make sure to familiarize yourself with the [Backgrounder](./Backgrounder) and
[Concepts: list API](./Concepts:-list-API) first. Facilities that described here are used by lists
described in the [SLL: lists](./SLL:-lists) document.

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

# [slist/ptr.js](https://github.com/uhop/list-toolkit/blob/master/src/slist/ptr.js)

This module contains the implementation of pointer objects used with the hosted singly linked list.

```js
import Ptr from 'list-toolkit/slist/ptr.js';
```

The same class is exported by [SList](./SLL:-lists#class-slist) module and as `SList.Ptr`.
In most cases users do not need to use this module directly. Usually, pointers are created
by the list methods, which are described in the [Concepts: list API](./Concepts:-list-API) document.

## Class `Ptr`

`Ptr` is based on [PtrBase](./SLL:-foundation#class-ptrbase) and inherits all its properties and methods.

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

`Ptr` adds the following methods:

| Member                          | Return Value  | Description                                    |  _O_   |
| ------------------------------- | ------------- | ---------------------------------------------- | :----: |
| `constructor(list, node, prev)` | `this`        | Create a new pointer to a node.                | _O(1)_ |
| `isHead`                        | boolean       | Checks if the pointer points to the head node. | _O(1)_ |
| `clone()`                       | ptr           | Create a copy of the pointer.                  | _O(1)_ |
| `removeCurrent()`               | node          | Remove the current node.                       | _O(1)_ |
| `addBefore(value)`              | ptr           | Add a new value node before the current node.  | _O(1)_ |
| `addNodeBefore(node)`           | ptr           | Add a new node before the current node.        | _O(1)_ |
| `addAfter(value)`               | ptr           | Add a new value node after the current node.   | _O(1)_ |
| `addNodeAfter(node)`            | ptr           | Add a new node after the current node.         | _O(1)_ |
| `insertBefore(list)`            | ptr or `null` | Insert a list before the current node.         | _O(1)_ |
| `insertAfter(list)`             | ptr or `null` | Insert a list after the current node.          | _O(1)_ |

### Notes on properties and methods

`removeCurrent()` removes the current node and moves to the next node.

All `addXXX()` methods return a new pointer to the newly added node.

All `insertXXX()` methods return a new pointer to the first node of the inserted list.
It can be `null` if the inserted list is empty.

## Exports

`Ptr` is exported as `Ptr` and as the default export.
