Heap is a data structure, which can be used to implement a priority queue efficiently.
See the [Wikipedia's Heap](<https://en.wikipedia.org/wiki/Heap_(data_structure)>) article for more details.
The toolkit provides an implementation of a [Binary Heap](https://en.wikipedia.org/wiki/Binary_heap).

This document describes the API of `MinHeap`.

See also: [LeftistHeap](./Heaps:-LeftistHeap) and [SkewHeap](./Heaps:-SkewHeap) for merge-based heap alternatives.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - an object with optional properties: `less` and `equal`:
    - `less(a, b)` - a function prototyped as `a < b` (the default)
    - `equal(a, b)` - a function prototyped as `a === b` (the default)
  - `value` - the value to be stored in the heap
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(n)_ - linear time proportional to the heap size
  - _O(log n)_ - logarithmic time
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [heap.js](https://github.com/uhop/list-toolkit/blob/master/src/heap.js)

This is the user-facing module. It exposes all exports from `heap/min-heap.js` (see below)
and the `MinHeap` class as the default export.

```js
import MinHeap from 'list-toolkit/heap.js';

const heap = new MinHeap();
```

# [heap/min-heap.js](https://github.com/uhop/list-toolkit/blob/master/src/heap/min-heap.js)

This is the implementation of the `MinHeap` class.

```js
import MinHeap from 'list-toolkit/heap/min-heap.js';
```

## Class `MinHeap`

This class provides the following methods:

| Member                                 | Return type  | Description                                                             |     _O_      |
| -------------------------------------- | ------------ | ----------------------------------------------------------------------- | :----------: |
| `constructor(options = null, ...args)` | `this`       | create a new heap                                                       |              |
| `length`                               | number       | the heap's size                                                         |    _O(1)_    |
| `isEmpty`                              | truthy/falsy | checks if the heap is empty                                             |    _O(1)_    |
| `top`                                  | any          | the heap's top element                                                  |    _O(1)_    |
| `peek()`                               | any          | the heap's top element                                                  |    _O(1)_    |
| `pop()`                                | any          | remove and return the heap's top element                                |  _O(log n)_  |
| `push(value)`                          | `this`       | add an element to the heap                                              |  _O(log n)_  |
| `pushPop(value)`                       | any          | add an element to the heap and remove and return the heap's top element |  _O(log n)_  |
| `replaceTop(value)`                    | any          | return the heap's top element and add an element to the heap            |  _O(log n)_  |
| `has(value)`                           | truthy/falsy | check if the heap contains an element                                   |    _O(n)_    |
| `findIndex(value)`                     | number       | return the index of an element or -1                                    |    _O(n)_    |
| `remove(value)`                        | `this`       | remove an element                                                       |    _O(n)_    |
| `removeByIndex(index)`                 | `this`       | remove an element by index                                              |  _O(log n)_  |
| `replace(value, newValue)`             | `this`       | replace an element                                                      |    _O(n)_    |
| `replaceByIndex(index, value)`         | `this`       | replace an element by index                                             |  _O(log n)_  |
| `updateTop()`                          | `this`       | update the heap after modifying the top element                         |  _O(log n)_  |
| `updateByIndex(index, isDecreased)`    | `this`       | update the heap after modifying an element                              |  _O(log n)_  |
| `clear()`                              | `this`       | remove all elements                                                     |    _O(1)_    |
| `releaseSorted()`                      | array        | remove all elements and return them in a reverse sorted order           | _O(n log n)_ |
| `merge(...args)`                       | `this`       | add other heaps or arrays to the heap                                   | _O(k log k)_ |
| `make(...args)`                        | `this`       | create a heap with the same options and add other heaps or arrays       |              |
| `clone()`                              | `this`       | create a copy of the heap                                               |    _O(n)_    |

### Notes on properties and methods

An `options` object can be passed to the constructor. Its `less`, `equal` and `compare` properties
are optional. The defaults are:

- `less = (a, b) => a < b`
- `equal = (a, b) => a === b`
- `compare = null`

Most likely you will need to change `less` suitably for your objects. In some cases, you may want
to redefine `equal`.

`compare` is a standard JavaScript comparison function (see [Array.prototype.sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) for more info). If it is
specified, it is used to define `less` and `equal` overwriting their values.

Methods that take `...args` use them to add to the heap. `args` can be either other heaps or arrays.
Such methods have complexity _O(k log k)_. If `args` are not supplied, the method has complexity _O(1)_.

`pushPop(value)` is a combination of `push(value)` and `pop()`. `replaceTop(value)` is a combination of
`pop()` and `push(value)`. They are provided because `push()` and `pop()` are often used together and
these methods can be implemented more efficiently than calling `push()` and `pop()` separately.

```js
// less efficient:
const value = heap.push(newValue).pop();

// more efficient:
const value = heap.pushPop(newValue);

// less efficient:
const value = heap.pop();
heap.push(newValue);

// more efficient:
const value = heap.replaceTop(newValue);
```

`updateTop()` is used when the top element should be modified. It breaks internal consistency of the heap.
The method rearranges the heap to make it consistent again. Logically this is a more efficient
implementation of the following algorithm:

```js
// less efficient:
const value = heap.pop();
// modify value ...
heap.push(value);

// vs.

// more efficient:
const value = heap.top;
// modify value ...
heap.updateTop();
```

`updateByIndex(index, isDecreased)` is used when an element should be modified. It is very similar to
`updateTop()`, except that it works on an element by index instead of on the top element.

## Exports

`MinHeap` class is exported as `MinHeap` and as the default export.
