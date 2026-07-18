Self-balancing binary search tree with amortized _O(log n)_ splaying operations and subtree-size augmentation (order statistics). Recently accessed nodes are splayed to the root, providing a natural caching effect. Set semantics: duplicates are not stored.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - an object with optional properties: `less` and `compare`:
    - `less(a, b)` - a function prototyped as `a < b` (the default)
    - `compare(a, b)` - a function prototyped as `a - b`. See [Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) for more info. Default: `null`.
      - If specified, it overrides `less`.
  - `value` - the value to be stored in the tree
  - `range` - an object with optional inclusive bounds: `from` and `to`
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(n)_ - linear time proportional to the tree size
  - _O(log n)_ - logarithmic time
  - _O(k)_ - linear time proportional to the argument size
  - _O(k log k)_ - linearithmic time proportional to the argument size

</details></p>

# [tree/splay-tree.js](https://github.com/uhop/list-toolkit/blob/master/src/tree/splay-tree.js)

Implementation of `SplayTree`.

```js
import SplayTree from 'list-toolkit/tree/splay-tree.js';
```

## Class `SplayTreeNode`

Properties: `value`, `left`, `right`, `parent`, `size` (subtree size: the node plus all descendants, maintained by the tree). Methods: `getMin()`, `getMax()` (subtree extremes).

## Class `SplayTree`

Methods:

| Member                    | Return type               | Description                                                                                      |      _O_      |
| ------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------ | :-----------: |
| `constructor(options)`    | `SplayTree`               | Create a new splay tree.                                                                         |    _O(1)_     |
| `root`                    | `SplayTreeNode` \| `null` | The root of the splay tree.                                                                      |    _O(1)_     |
| `size`                    | number                    | The number of nodes in the splay tree.                                                           |    _O(1)_     |
| `compare`                 | function \| null          | Comparator from `options` (or null if `less` was given instead).                                 |    _O(1)_     |
| `less`                    | function                  | Less-than function (derived from `compare` if both are given).                                   |    _O(1)_     |
| `isEmpty`                 | truthy/falsy              | Checks if the splay tree is empty.                                                               |    _O(1)_     |
| `length`                  | number                    | The number of nodes in the splay tree. An alias of `size`.                                       |    _O(1)_     |
| `getMin()`                | `SplayTreeNode` \| `null` | Minimum node, or `null` on empty tree.                                                           | _O(log n)_ \* |
| `getMax()`                | `SplayTreeNode` \| `null` | Maximum node, or `null` on empty tree.                                                           | _O(log n)_ \* |
| `find(value)`             | `SplayTreeNode` or `null` | Find the node in the splay tree with the specified value.                                        | _O(log n)_ \* |
| `has(value)`              | boolean                   | Checks if the specified value is present.                                                        | _O(log n)_ \* |
| `floor(value)`            | `SplayTreeNode` or `null` | The node with the greatest value ≤ `value`.                                                      | _O(log n)_ \* |
| `ceil(value)`             | `SplayTreeNode` or `null` | The node with the smallest value ≥ `value`.                                                      | _O(log n)_ \* |
| `at(index)`               | `SplayTreeNode` or `null` | The node at a position in sorted order. Negative indices count from the end.                     | _O(log n)_ \* |
| `indexOf(value)`          | number                    | The position of the specified value in sorted order, or `-1` if absent.                          | _O(log n)_ \* |
| `promote(value)`          | `SplayTreeNode` or `null` | Find and promote (splay) the node in the splay tree with the specified value.                    |  _O(log n)_   |
| `splay(node)`             | `this`                    | Splay the specified node in the splay tree to the top.                                           |  _O(log n)_   |
| `insert(value)`           | `this`                    | Insert the specified value into the splay tree. Duplicates are not stored.                       |  _O(log n)_   |
| `remove(value)`           | `this`                    | Remove the specified value from the splay tree.                                                  |  _O(log n)_   |
| `clear()`                 | `this`                    | Clear the splay tree.                                                                            |    _O(1)_     |
| `splitMaxTree(value)`     | `SplayTree`               | Split off values greater than the specified value into a new tree.                               |  _O(log n)_   |
| `join(tree)`              | `this`                    | Join the specified splay tree with the splay tree.                                               |  _O(log n)_   |
| `joinMaxTreeUnsafe(tree)` | `this`                    | Like `join` but skips the max-vs-min check; caller guarantees `tree` values exceed `this`'s max. |  _O(log n)_   |
| `[Symbol.iterator]()`     | iterator                  | Get an iterator for the splay tree.                                                              |    _O(1)_     |
| `getIterator(range)`      | iterable                  | Ascending values within inclusive `{from, to}` bounds.                                           |    _O(1)_     |
| `getNodeIterator(range)`  | iterable                  | Ascending nodes within inclusive `{from, to}` bounds.                                            |    _O(1)_     |
| `getReverseIterator()`    | iterable                  | Get an iterator for the splay tree in reverse order.                                             |    _O(1)_     |

\* Read-only: does not splay. The cost is _O(depth)_ — _O(log n)_ on a balanced shape, _O(n)_ worst case on a degenerate one — and read-only lookups carry no amortized guarantee of their own. The unstarred _O(log n)_ entries are amortized bounds of splaying operations.

Static members:

| Member                  | Return type | Description                                                |     _O_      |
| ----------------------- | ----------- | ---------------------------------------------------------- | :----------: |
| `from(values, options)` | `SplayTree` | Create a splay tree from an iterable.                      | _O(k log k)_ |
| `defaults`              | object      | Default `{less, compare}` used when `options` are omitted. |    _O(1)_    |

### Notes on properties and methods

No strict balancing invariant — a single splaying operation is _O(n)_ worst case, _O(log n)_ amortized.

The amortized bound is maintained only by splaying accesses: `promote()`, `insert()`, `remove()`, `splitMaxTree()`, `join()`. `find()` and the other read-only lookups do not splay — a lookup-only workload on an adversarial shape stays _O(n)_ per operation. Use `promote()` (= `find()` + `splay()`) when the access pattern should adapt the tree.

Set semantics: duplicates are not stored. `insert()` of an existing value splays its node to the root and leaves the tree unchanged.

Every node maintains its subtree size (`node.size`), which powers the order statistics (`at()`, `indexOf()`) and the _O(log n)_ `splitMaxTree()` at a constant per-node space cost. Size maintenance makes rotations measurably more expensive (see `bench/bench-trees.js`: pure insert/remove churn is ~1.4x slower than an unaugmented tree, while split+join is orders of magnitude faster).

`splitMaxTree(value)` moves nodes with values greater than `value` into a new tree — amortized _O(log n)_. `join(tree)` merges `tree` into `this`; most efficient (amortized _O(log n)_) when `tree` values exceed the current maximum, otherwise it falls back to per-value inserts. The argument tree is cleared.

## Exports

`SplayTree` is the default export. `SplayTreeNode` is exported by name.
