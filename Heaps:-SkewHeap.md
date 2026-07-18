Node-based [skew heap](https://en.wikipedia.org/wiki/Skew_heap) with efficient merge. Simpler variant of [LeftistHeap](./Heaps:-LeftistHeap) — unconditionally swaps children during merges instead of tracking rank.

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
  - _O(log n)_ - amortized logarithmic time
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [heap/skew-heap.js](https://github.com/uhop/list-toolkit/blob/master/src/heap/skew-heap.js)

Implementation of `SkewHeap`.

```js
import SkewHeap from 'list-toolkit/heap/skew-heap.js';

const heap = new SkewHeap();
```

## Class `SkewHeapNode`

Internal node. Properties: `value`, `left`, `right`. Methods: `clear()`, `clone()`.

## Class `SkewHeap`

Methods:

| Member                                 | Return type  | Description                                          |     _O_      |
| -------------------------------------- | ------------ | ---------------------------------------------------- | :----------: |
| `constructor(options = null, ...args)` | `this`       | create a new heap                                    |              |
| `root`                                 | node \| null | the root node of the merge tree                      |    _O(1)_    |
| `size`                                 | number       | the heap's size (writable; kept in sync by mutators) |    _O(1)_    |
| `length`                               | number       | alias getter for `size`                              |    _O(1)_    |
| `isEmpty`                              | truthy/falsy | checks if the heap is empty                          |    _O(1)_    |
| `top`                                  | any          | the heap's top element                               |    _O(1)_    |
| `peek()`                               | any          | the heap's top element                               |    _O(1)_    |
| `pop()`                                | any          | remove and return the heap's top element             |  _O(log n)_  |
| `push(value)`                          | `this`       | add an element to the heap                           |  _O(log n)_  |
| `pushPop(value)`                       | any          | add an element and remove and return the top element |  _O(log n)_  |
| `replaceTop(value)`                    | any          | return the top element and add a new element         |  _O(log n)_  |
| `clear()`                              | `this`       | remove all elements                                  |    _O(1)_    |
| `merge(...args)`                       | `this`       | merge other skew heaps into this heap                | _O(k log k)_ |
| `clone()`                              | `SkewHeap`   | create a deep copy of the heap                       |    _O(n)_    |

### Notes on properties and methods

Optional `options`: `less` (default `(a, b) => a < b`), `compare` (standard comparator; if specified, derives `less`).

`...args` accepts other `SkewHeap` instances; source heaps are cleared after merge.

`pushPop(value)` = push then pop; `replaceTop(value)` = pop then push. Both more efficient than separate calls.

The skew merge is iterative — _O(1)_ auxiliary space, and measurably faster than the recursive formulation it replaced (~1.4×: 1.88ms vs 2.67ms on the 10k push+pop cycle, 2026-07-18; the recursive variant is archived in `bench/bench-heaps.js`). A single merge can still take worst _O(n)_ **time** with no structural bound (reached through `push`/`pop`/`pushPop`/`replaceTop` too — contrast [LeftistHeap](./Heaps:-LeftistHeap), whose rank bounds the merge path at _O(log n)_); amortized _O(log n)_. `clone()` is iterative with a heap-allocated explicit stack — deep spines cannot overflow the call stack.

### Static methods

| Member                          | Return type | Description                    |     _O_      |
| ------------------------------- | ----------- | ------------------------------ | :----------: |
| `SkewHeap.from(array, options)` | `SkewHeap`  | create a heap from an iterable | _O(k log k)_ |

## Exports

`SkewHeap` is the default export. `SkewHeapNode` is exported by name.
