Probabilistic ordered container with expected _O(log n)_ search, insert, and remove. A skip list is a stack of ever-sparser singly linked lanes over a doubly linked bottom lane: searches start at the top lane and drop down, skipping large runs of nodes. Unlike [SplayTree](./Trees:-SplayTree), performance does not depend on access patterns: the expected bound holds without any adaptive restructuring.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - an object with optional properties:
    - `less(a, b)` - a function prototyped as `a < b` (the default)
    - `compare(a, b)` - a function prototyped as `a - b`. See [Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) for more info. Default: `null`.
      - If specified, it overrides `less`.
    - `p` - probability of promoting a node one level up. Default: `0.5`.
    - `maxLevel` - maximum tower height. Default: `32`.
    - `random()` - random source returning numbers in `[0, 1)`. Default: `Math.random`. Inject for deterministic behavior (e.g., tests).
  - `value` - the value to be stored in the list
  - `range` - an object with optional inclusive value bounds: `from` and `to`
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(log n)_ - expected logarithmic time (with high probability)
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [skip-list.js](https://github.com/uhop/list-toolkit/blob/master/src/skip-list.js)

Implementation of `SkipList`.

```js
import SkipList from 'list-toolkit/skip-list.js';

const list = SkipList.from([5, 3, 7, 1, 4]);
for (const value of list) console.log(value); // 1, 3, 4, 5, 7
console.log(list.floor(6).value); // 5
console.log(list.ceil(6).value); // 7
for (const value of list.getIterator({from: 3, to: 5})) console.log(value); // 3, 4, 5
```

## Class `SkipListNode`

Properties: `value`, `next` (array of forward pointers, index 0 is the bottom lane), `prev` (previous node on the bottom lane), `level` (tower height).

## Class `SkipList`

Methods:

| Member                   | Return type              | Description                                              |    _O_     |
| ------------------------ | ------------------------ | -------------------------------------------------------- | :--------: |
| `constructor(options)`   | `SkipList`               | Create a new skip list.                                  |   _O(1)_   |
| `size`                   | number                   | The number of elements.                                  |   _O(1)_   |
| `length`                 | number                   | The number of elements. An alias of `size`.              |   _O(1)_   |
| `isEmpty`                | truthy/falsy             | Checks if the skip list is empty.                        |   _O(1)_   |
| `compare`                | function \| null         | Comparator from `options` (or `null` if `less` is used). |   _O(1)_   |
| `less`                   | function                 | Less-than function (derived from `compare` if given).    |   _O(1)_   |
| `getMin()`               | `SkipListNode` \| `null` | The node with the minimum value.                         |   _O(1)_   |
| `getMax()`               | `SkipListNode` \| `null` | The node with the maximum value.                         |   _O(1)_   |
| `find(value)`            | `SkipListNode` \| `null` | Find the node with the specified value.                  | _O(log n)_ |
| `has(value)`             | boolean                  | Check if the value is present.                           | _O(log n)_ |
| `floor(value)`           | `SkipListNode` \| `null` | The node with the greatest value ≤ `value`.              | _O(log n)_ |
| `ceil(value)`            | `SkipListNode` \| `null` | The node with the smallest value ≥ `value`.              | _O(log n)_ |
| `insert(value)`          | `this`                   | Insert the value. Duplicates are ignored.                | _O(log n)_ |
| `remove(value)`          | `this`                   | Remove the value. Missing values are ignored.            | _O(log n)_ |
| `popFront()`             | value \| `undefined`     | Remove and return the minimum value.                     |   _O(1)_   |
| `clear()`                | `this`                   | Clear the skip list.                                     |   _O(1)_   |
| `[Symbol.iterator]()`    | iterator                 | Iterate over values in ascending order.                  |   _O(1)_   |
| `getIterator(range)`     | iterable                 | Iterate over values within the inclusive range.          | _O(log n)_ |
| `getNodeIterator(range)` | iterable                 | Iterate over nodes within the inclusive range.           | _O(log n)_ |
| `getReverseIterator()`   | iterable                 | Iterate over values in descending order.                 |   _O(1)_   |

Static members:

| Member                  | Return type | Description                                             |     _O_      |
| ----------------------- | ----------- | ------------------------------------------------------- | :----------: |
| `from(values, options)` | `SkipList`  | Create a skip list from an iterable.                    | _O(k log k)_ |
| `defaults`              | object      | Default `{less, compare, p, maxLevel, random}` options. |    _O(1)_    |

### Notes on properties and methods

All logarithmic bounds are **expected** (with high probability), not worst-case — the structure is randomized. The defaults (`p = 0.5`, `maxLevel = 32`) comfortably cover billions of elements.

`popFront()` makes the skip list usable as a priority queue with unique priorities; unlike heap-based queues, the whole queue is iterable in order at any moment.

`getIterator({from, to})` and `getNodeIterator({from, to})` yield elements in `[from, to]` (both bounds inclusive and optional) — a cheap ordered range scan.

Reads (`find`, `has`, `floor`, `ceil`, iteration) never mutate the structure and keep the expected bound, making the skip list preferable to a splay tree for read-mostly workloads and shared data — a [SplayTree](./Trees:-SplayTree)'s read-only lookups don't splay, so they carry no amortized guarantee of their own. A splay tree remains preferable when access patterns are highly skewed and its move-to-root locality pays off.

## Exports

`SkipList` is the default export. `SkipList` and `SkipListNode` are also exported by name.
