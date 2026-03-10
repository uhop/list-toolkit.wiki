Utilities for inspecting null-terminated (NT) lists and converting between NT and circular formats. Works with both DLL and SLL.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - an optional options object, which contains `nextName` and `prevName` link names with default values `"next"` and `"prev"`.
    - Only doubly linked lists use `prevName`.
  - `head` - the first node object of the list
  - `node` - a node object in the list
  - `list` - a returned object with two properties: `head` and `tail`. `head` is the first node of the list and `tail` is the last one.
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(n)_ - linear time proportional to the list size
  - _O(k)_ - linear time proportional to the list/range argument size

</details></p>

# [nt-utils.js](https://github.com/uhop/list-toolkit/blob/master/src/nt-utils.js)

Functions for null-terminated lists.

```js
import {makeSListFromNTList} from 'list-toolkit/nt-utils.js';
```

Exported functions:

| Function                                 | Return Value | Description                                      |  _O_   |
| ---------------------------------------- | ------------ | ------------------------------------------------ | :----: |
| `isNTList(head, options)`                | boolean      | Check if the list is an NT list.                 | _O(n)_ |
| `getNTListTail(head, options)`           | node         | Get the last node of the NT list.                | _O(n)_ |
| `getNTListHead(node, options)`           | node         | Get the first node of the NT doubly linked list. | _O(n)_ |
| `getNTListLength(head, options)`         | number       | Get the length of the NT list.                   | _O(n)_ |
| `makeListFromNTList(node, options)`      | list         | Convert the NT list to a doubly linked list.     | _O(n)_ |
| `makeSListFromNTList(head, options)`     | list         | Convert the NT list to a singly linked list.     | _O(n)_ |
| `makeNTListFromList(head, options)`      | list         | Convert the DLL list to an NT list.              | _O(1)_ |
| `makeNTListFromSListFast(head, options)` | list         | Convert the SLL list to a NT singly linked list. | _O(1)_ |
| `makeNTListFromSList(head, options)`     | list         | Convert the SLL list to a NT singly linked list. | _O(n)_ |

`isNTList()` returns `true` if following next links reaches `null`; returns `false` if the traversal loops back (circular list). Works with DLL and SLL.

`getNTListTail()` follows next links to the last node. `getNTListHead()` follows prev links to the first node (DLL only). `getNTListLength()` counts nodes.

All `makeXXX()` functions modify nodes in place and return `{head, tail}`.

`makeXXXFromNTList()` functions produce headless circular lists usable by [ExtList](./DLL:-external-lists#class-extlist) / [ExtSList](./SLL:-external-lists#class-extslist), or convertible to hosted lists via `List.fromExtList()` / `SList.fromExtList()`.

`makeNTListFromXXX()` functions convert headless circular lists to NT lists. They do not detach nodes from hosted lists — use `releaseNTList()` for that.

`makeNTListFromSListFast()` is _O(1)_ but rotates the list: the original head becomes the tail. `makeNTListFromSList()` preserves order in _O(n)_.
