Node-based [leftist heap](https://en.wikipedia.org/wiki/Leftist_tree) with efficient merge. Unlike array-based [MinHeap](./Heaps:-MinHeap), merge is the fundamental primitive.

See also: [SkewHeap](./Heaps:-SkewHeap) — simpler merge-based heap with similar amortized performance.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - an object with optional properties: `less` and `compare`:
    - `less(a, b)` - a function prototyped as `a < b` (the default)
    - `compare(a, b)` - a standard comparison function. If specified, it overrides `less`.
  - `value` - the value to be stored in the heap
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(n)_ - linear time proportional to the heap size
  - _O(log n)_ - logarithmic time
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [heap/leftist-heap.js](https://github.com/uhop/list-toolkit/blob/master/src/heap/leftist-heap.js)

Implementation of `LeftistHeap`.

```js
import LeftistHeap from 'list-toolkit/heap/leftist-heap.js';

const heap = new LeftistHeap();
```

## Class `LeftistHeapNode`

Internal node. Properties: `value`, `left`, `right`, `s` (rank). Methods: `clear()`, `clone()`.

## Class `LeftistHeap`

Methods:

| Member                                 | Return type   | Description                                          |     _O_      |
| -------------------------------------- | ------------- | ---------------------------------------------------- | :----------: |
| `constructor(options = null, ...args)` | `this`        | create a new heap                                    |              |
| `root`                                 | node \| null  | the root node of the merge tree                      |    _O(1)_    |
| `size`                                 | number        | the heap's size (writable; kept in sync by mutators) |    _O(1)_    |
| `length`                               | number        | alias getter for `size`                              |    _O(1)_    |
| `isEmpty`                              | truthy/falsy  | checks if the heap is empty                          |    _O(1)_    |
| `top`                                  | any           | the heap's top element                               |    _O(1)_    |
| `peek()`                               | any           | the heap's top element                               |    _O(1)_    |
| `pop()`                                | any           | remove and return the heap's top element             |  _O(log n)_  |
| `push(value)`                          | `this`        | add an element to the heap                           |  _O(log n)_  |
| `pushPop(value)`                       | any           | add an element and remove and return the top element |  _O(log n)_  |
| `replaceTop(value)`                    | any           | return the top element and add a new element         |  _O(log n)_  |
| `clear()`                              | `this`        | remove all elements                                  |    _O(1)_    |
| `merge(...args)`                       | `this`        | merge other leftist heaps into this heap             | _O(k log k)_ |
| `clone()`                              | `LeftistHeap` | create a deep copy of the heap                       |    _O(n)_    |

### Notes on properties and methods

Optional `options`: `less` (default `(a, b) => a < b`), `compare` (standard comparator; if specified, derives `less`).

`...args` accepts other `LeftistHeap` instances; source heaps are cleared after merge.

`pushPop(value)` = push then pop; `replaceTop(value)` = pop then push. Both more efficient than separate calls.

The merge recursion is bounded by the leftist rank — _O(log n)_ stack. `clone()` is iterative: its explicit stack is heap-allocated, so deep left spines cannot overflow the call stack (and cloned nodes keep their ranks).

### Static methods

| Member                             | Return type   | Description                    |     _O_      |
| ---------------------------------- | ------------- | ------------------------------ | :----------: |
| `LeftistHeap.from(array, options)` | `LeftistHeap` | create a heap from an iterable | _O(k log k)_ |

## Exports

`LeftistHeap` is the default export. `LeftistHeapNode` is exported by name.
