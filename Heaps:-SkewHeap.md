A skew heap is a merge-based heap data structure.
See the [Wikipedia's Skew heap](https://en.wikipedia.org/wiki/Skew_heap) article for more details.

Unlike [MinHeap](./Heaps:-MinHeap), which is array-based, `SkewHeap` is a node-based tree
where the merge operation is the fundamental primitive. A skew heap is a simpler variant of
a [LeftistHeap](./Heaps:-LeftistHeap) that unconditionally swaps children during merges
instead of maintaining rank information.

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

This is the implementation of the `SkewHeap` class.

```js
import SkewHeap from 'list-toolkit/heap/skew-heap.js';

const heap = new SkewHeap();
```

## Class `SkewHeapNode`

`SkewHeapNode` is used internally to represent nodes in the skew heap. It defines the following properties:

- `value` &mdash; the value of the node
- `left` &mdash; the left child
- `right` &mdash; the right child

And the following methods:

- `clear()` &mdash; reset children to `null`
- `clone()` &mdash; recursively clone the subtree

## Class `SkewHeap`

This class provides the following methods:

| Member                                 | Return type  | Description                                          |     _O_      |
| -------------------------------------- | ------------ | ---------------------------------------------------- | :----------: |
| `constructor(options = null, ...args)` | `this`       | create a new heap                                    |              |
| `length`                               | number       | the heap's size                                      |    _O(1)_    |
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

An `options` object can be passed to the constructor. Its `less` and `compare` properties
are optional. The defaults are:

- `less = (a, b) => a < b`
- `compare = null`

If `compare` is specified, it is used to derive `less`, overwriting its value.

Methods that take `...args` use them to merge into the heap. `args` should be other `SkewHeap` instances.
The source heaps are cleared after the merge.

`pushPop(value)` is a combination of `push(value)` and `pop()`. `replaceTop(value)` is a combination of
`pop()` and `push(value)`. They are provided because they can be implemented more efficiently
than calling `push()` and `pop()` separately.

### Static methods

| Member                          | Return type | Description                    |     _O_      |
| ------------------------------- | ----------- | ------------------------------ | :----------: |
| `SkewHeap.from(array, options)` | `SkewHeap`  | create a heap from an iterable | _O(k log k)_ |

## Exports

`SkewHeap` is exported as `SkewHeap` and as the default export.
`SkewHeapNode` is exported by name.
