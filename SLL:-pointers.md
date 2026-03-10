SLL pointers track the previous node, enabling _O(1)_ insert/remove operations that would otherwise be impossible.

Prerequisites: [Backgrounder](./Backgrounder), [Concepts: list API](./Concepts:-list-API). Used by [SLL: lists](./SLL:-lists).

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

Pointer implementation for hosted singly linked lists.

```js
import Ptr from 'list-toolkit/slist/ptr.js';
```

Also exported by [SList](./SLL:-lists#class-slist) as `SList.Ptr`. Typically created via list methods rather than imported directly.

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

`removeCurrent()` removes the current node and advances to the next. `addXXX()` returns a pointer to the new node. `insertXXX()` returns a pointer to the first inserted node (or `null` if the list was empty).

## Exports

`Ptr` is exported as `Ptr` and as the default export.
