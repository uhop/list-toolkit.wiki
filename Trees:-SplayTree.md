Self-balancing binary search tree with amortized _O(log n)_ operations. Recently accessed nodes are splayed to the root, providing a natural caching effect.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - an object with optional properties: `less` and `compare`:
    - `less(a, b)` - a function prototyped as `a < b` (the default)
    - `compare(a, b)` - a function prototyped as `a - b`. See [Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) for more info. Default: `null`.
      - If specified, it overrides `less`.
  - `value` - the value to be stored in the tree
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(n)_ - linear time proportional to the tree size
  - _O(log n)_ - logarithmic time
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [tree/splay-tree.js](https://github.com/uhop/list-toolkit/blob/master/src/tree/splay-tree.js)

Implementation of `SplayTree`.

```js
import SplayTree from 'list-toolkit/tree/splay-tree.js';
```

## Class `SplayTreeNode`

Properties: `value`, `left`, `right`, `parent`. Methods: `getMin()`, `getMax()` (subtree extremes).

## Class `SplayTree`

Methods:

| Member                    | Return type               | Description                                                                                      |    _O_     |
| ------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------ | :--------: |
| `constructor(options)`    | `SplayTree`               | Create a new splay tree.                                                                         |   _O(1)_   |
| `root`                    | `SplayTreeNode` \| `null` | The root of the splay tree.                                                                      |   _O(1)_   |
| `size`                    | number                    | The number of nodes in the splay tree.                                                           |   _O(1)_   |
| `compare`                 | function \| null          | Comparator from `options` (or null if `less` was given instead).                                 |   _O(1)_   |
| `less`                    | function                  | Less-than function (derived from `compare` if both are given).                                   |   _O(1)_   |
| `isEmpty`                 | truthy/falsy              | Checks if the splay tree is empty.                                                               |   _O(1)_   |
| `length`                  | number                    | The number of nodes in the splay tree. An alias of `size`.                                       |   _O(1)_   |
| `getMin()`                | `SplayTreeNode` \| `null` | Minimum node, or `null` on empty tree.                                                           | _O(log n)_ |
| `getMax()`                | `SplayTreeNode` \| `null` | Maximum node, or `null` on empty tree.                                                           | _O(log n)_ |
| `find(value)`             | `SplayTreeNode` or `null` | Find the node in the splay tree with the specified value.                                        | _O(log n)_ |
| `promote(value)`          | `SplayTreeNode` or `null` | Find and promote the node in the splay tree with the specified value.                            | _O(log n)_ |
| `splay(node)`             | `this`                    | Splay the specified node in the splay tree to the top.                                           | _O(log n)_ |
| `insert(value)`           | `this`                    | Insert the specified value into the splay tree.                                                  | _O(log n)_ |
| `remove(value)`           | `this`                    | Remove the specified value from the splay tree.                                                  | _O(log n)_ |
| `clear()`                 | `this`                    | Clear the splay tree.                                                                            |   _O(1)_   |
| `splitMaxTree(value)`     | `SplayTree`               | Split the splay tree at the maximum node with the specified value.                               |   _O(n)_   |
| `join(tree)`              | `this`                    | Join the specified splay tree with the splay tree.                                               | _O(log n)_ |
| `joinMaxTreeUnsafe(tree)` | `this`                    | Like `join` but skips the max-vs-min check; caller guarantees `tree` values exceed `this`'s max. | _O(log n)_ |
| `[Symbol.iterator]()`     | iterator                  | Get an iterator for the splay tree.                                                              |   _O(1)_   |
| `getReverseIterator()`    | iterator                  | Get an iterator for the splay tree in reverse order.                                             |   _O(1)_   |

Static members:

| Member                  | Return type | Description                                                |  _O_   |
| ----------------------- | ----------- | ---------------------------------------------------------- | :----: |
| `from(values, options)` | `SplayTree` | Create a splay tree from an iterable.                      | _O(k)_ |
| `defaults`              | object      | Default `{less, compare}` used when `options` are omitted. | _O(1)_ |

### Notes on properties and methods

No strict balancing invariant — worst case is _O(n)_, but amortized _O(log n)_.

`splay(node)` rotates the node to root. `find()` does not splay; `promote()` = `find()` + `splay()`.

`splitMaxTree(value)` moves nodes with values greater than `value` into a new tree — _O(n)_: subtree sizes are recomputed by a recursive walk, which is also _O(n)_ stack on degenerate (chain-shaped) trees. `join(tree)` merges `tree` into `this`; most efficient when `tree` values exceed the current maximum. The argument tree is cleared.

## Exports

`SplayTree` is the default export. `SplayTreeNode` is exported by name.
