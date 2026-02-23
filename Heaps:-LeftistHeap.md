A leftist heap is a merge-based heap data structure.
See the [Wikipedia's Leftist tree](https://en.wikipedia.org/wiki/Leftist_tree) article for more details.

Unlike [MinHeap](./Heaps:-MinHeap), which is array-based, `LeftistHeap` is a node-based tree
where the merge operation is the fundamental primitive. This makes merging two heaps very efficient.

See also: [SkewHeap](./Heaps:-SkewHeap) &mdash; a simpler merge-based heap with similar amortized performance.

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

This is the implementation of the `LeftistHeap` class.

```js
import LeftistHeap from 'list-toolkit/heap/leftist-heap.js';

const heap = new LeftistHeap();
```

## Class `LeftistHeapNode`

`LeftistHeapNode` is used internally to represent nodes in the leftist heap. It defines the following properties:

- `value` &mdash; the value of the node
- `left` &mdash; the left child
- `right` &mdash; the right child
- `s` &mdash; the s-value (rank) used to maintain the leftist property

And the following methods:

- `clear()` &mdash; reset children to `null` and `s` to 1
- `clone()` &mdash; recursively clone the subtree

## Class `LeftistHeap`

This class provides the following methods:

| Member                                 | Return type   | Description                                          |     _O_      |
| -------------------------------------- | ------------- | ---------------------------------------------------- | :----------: |
| `constructor(options = null, ...args)` | `this`        | create a new heap                                    |              |
| `length`                               | number        | the heap's size                                      |    _O(1)_    |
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

An `options` object can be passed to the constructor. Its `less` and `compare` properties
are optional. The defaults are:

- `less = (a, b) => a < b`
- `compare = null`

If `compare` is specified, it is used to derive `less`, overwriting its value.

Methods that take `...args` use them to merge into the heap. `args` should be other `LeftistHeap` instances.
The source heaps are cleared after the merge.

`pushPop(value)` is a combination of `push(value)` and `pop()`. `replaceTop(value)` is a combination of
`pop()` and `push(value)`. They are provided because they can be implemented more efficiently
than calling `push()` and `pop()` separately.

### Static methods

| Member                             | Return type   | Description                    |     _O_      |
| ---------------------------------- | ------------- | ------------------------------ | :----------: |
| `LeftistHeap.from(array, options)` | `LeftistHeap` | create a heap from an iterable | _O(k log k)_ |

## Exports

`LeftistHeap` is exported as `LeftistHeap` and as the default export.
`LeftistHeapNode` is exported by name.
