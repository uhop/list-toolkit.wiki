Heap is a data structure, which can be used to implement a priority queue efficiently.
See the [Wikipedia's Heap](https://en.wikipedia.org/wiki/Heap_(data_structure)) article for more details.
The toolkit provides an implementation of a [Binary Heap](https://en.wikipedia.org/wiki/Binary_heap).

This document describes the API of `MinHeap`.

See also: [LeftistHeap](./Heaps:-LeftistHeap) and [SkewHeap](./Heaps:-SkewHeap) for merge-based heap alternatives.

<p><details>
<summary>Legend for tables</summary>

* **API**
  * `options` - an object with optional properties: `less` and `equal`:
    * `less(a, b)` - a function prototyped as `a < b` (the default)
    * `equal(a, b)` - a function prototyped as `a === b` (the default)
  * `value` - the value to be stored in the heap
* **Complexity**
  * *O* - complexity of an operation
  * *O(1)* - constant time
  * *O(n)* - linear time proportional to the heap size
  * *O(log n)* - logarithmic time
  * *O(k)* - linear time proportional to the argument size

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

| Member | Return type | Description | *O* |
|------|-----------|-----|:-----:|
| `constructor(options = null, ...args)` | `this` | create a new heap |  |
| `length` | number | the heap's size | *O(1)* |
| `isEmpty` | truthy/falsy | checks if the heap is empty | *O(1)* |
| `top` | any | the heap's top element | *O(1)* |
| `peek()` | any | the heap's top element | *O(1)* |
| `pop()` | any | remove and return the heap's top element | *O(log n)* |
| `push(value)` | `this` | add an element to the heap | *O(log n)* |
| `pushPop(value)` | any | add an element to the heap and remove and return the heap's top element | *O(log n)* |
| `replaceTop(value)` | any | return the heap's top element and add an element to the heap | *O(log n)* |
| `has(value)` | truthy/falsy | check if the heap contains an element | *O(n)* |
| `findIndex(value)` | number | return the index of an element or -1 | *O(n)* |
| `remove(value)` | `this` | remove an element | *O(n)* |
| `removeByIndex(index)` | `this` | remove an element by index | *O(log n)* |
| `replace(value, newValue)` | `this` | replace an element | *O(n)* |
| `replaceByIndex(index, value)` | `this` | replace an element by index | *O(log n)* |
| `updateTop()` | `this` | update the heap after modifying the top element | *O(log n)* |
| `updateByIndex(index, isDecreased)` | `this` | update the heap after modifying an element | *O(log n)* |
| `clear()` | `this` | remove all elements | *O(1)* |
| `releaseSorted()` | array | remove all elements and return them in a reverse sorted order | *O(n log n)* |
| `merge(...args)` | `this` | add other heaps or arrays to the heap | *O(k log k)* |
| `make(...args)` | `this` | create a heap with the same options and add other heaps or arrays |  |
| `clone()` | `this` | create a copy of the heap | *O(n)* |

### Notes on properties and methods

An `options` object can be passed to the constructor. Its `less`, `equal` and `compare` properties
are optional. The defaults are:

* `less = (a, b) => a < b`
* `equal = (a, b) => a === b`
* `compare = null`

Most likely you will need to change `less` suitably for your objects. In some cases, you may want
to redefine `equal`.

`compare` is a standard JavaScript comparison function (see [Array.prototype.sort](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) for more info). If it is
specified, it is used to define `less` and `equal` overwriting their values.

Methods that take `...args` use them to add to the heap. `args` can be either other heaps or arrays.
Such methods have complexity *O(k log k)*. If `args` are not supplied, the method has complexity *O(1)*.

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
