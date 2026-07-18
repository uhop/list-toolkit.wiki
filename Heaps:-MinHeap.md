Array-based [binary min-heap](<https://en.wikipedia.org/wiki/Heap_(data_structure)>) for priority-queue use cases.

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

User-facing module. Re-exports everything from `heap/min-heap.js`; default export is `MinHeap`.

```js
import MinHeap from 'list-toolkit/heap.js';

const heap = new MinHeap();
```

# [heap/min-heap.js](https://github.com/uhop/list-toolkit/blob/master/src/heap/min-heap.js)

Implementation of `MinHeap`.

```js
import MinHeap from 'list-toolkit/heap/min-heap.js';
```

## Class `MinHeap`

Methods:

| Member                                 | Return type  | Description                                                             |     _O_      |
| -------------------------------------- | ------------ | ----------------------------------------------------------------------- | :----------: |
| `constructor(options = null, ...args)` | `this`       | create a new heap                                                       |              |
| `length`                               | number       | the heap's size                                                         |    _O(1)_    |
| `size`                                 | number       | an alias for `length`                                                   |    _O(1)_    |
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

Optional `options`: `less` (default `(a, b) => a < b`), `equal` (default `(a, b) => a === b`), `compare` (standard comparator; if specified, derives `less` and `equal`).

`...args` in constructor/merge/make accept other heaps or arrays (_O(k log k)_; _O(1)_ without args). `merge` concatenates before re-heapifying — it transiently duplicates the combined storage, _O(n + k)_ peak auxiliary space.

A 4-ary variant was measured and rejected (2026-07-18, `bench/bench-heap4.js`, kept as the archived experiment): 0–18% faster depending on workload and element-type mix, never slower — but in JavaScript comparator calls dominate, so the shallower tree does not deliver the decisive win it does in systems languages, and a faithful 4-ary is a full parallel implementation (the instance methods delegate to the hand-inlined binary statics). Binary stays.

`pushPop(value)` = push then pop; `replaceTop(value)` = pop then push. Both more efficient than separate calls:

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

`updateTop()` restores heap order after mutating the top element in place:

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

`updateByIndex(index, isDecreased)` is the index-based equivalent of `updateTop()`.

## Static methods

`MinHeap` exposes its core operations as static methods that work directly on a heap-ordered array. Use these when you want heap behavior without instantiating a `MinHeap` (cheaper for one-shot use, easier to integrate with arrays that callers already own). All accept a `less` (and where applicable `equal`) function that defaults to `(a, b) => a < b` / `(a, b) => a === b`.

| Static                                                        | Return type      | Description                                                                                                                                               |     _O_      |
| ------------------------------------------------------------- | ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------: |
| `MinHeap.build(array, less?)`                                 | array            | Heapify `array` in place. Returns the same array.                                                                                                         |    _O(n)_    |
| `MinHeap.from(array, options?)`                               | `MinHeap`        | Build a `MinHeap` instance from `array` (heapifies a copy or the original — see source).                                                                  |    _O(n)_    |
| `MinHeap.sort(heapArray, less?)`                              | array            | Heap-sort `heapArray` in place. Returns the array in **reverse-sorted** (descending) order.                                                               | _O(n log n)_ |
| `MinHeap.push(heapArray, item, less?)`                        | array            | Push `item` onto a heap-ordered array.                                                                                                                    |  _O(log n)_  |
| `MinHeap.pop(heapArray, less?)`                               | T \| `undefined` | Pop and return the minimum (`undefined` on empty).                                                                                                        |  _O(log n)_  |
| `MinHeap.pushPop(heapArray, item, less?)`                     | T                | Push then pop in one operation. Returns the minimum element (which may be `item` if it would be the new minimum).                                         |  _O(log n)_  |
| `MinHeap.replaceTop(heapArray, item, less?)`                  | T \| `undefined` | Pop the minimum then push `item`. On an empty array, seeds index 0 with `item` and returns `undefined`.                                                   |  _O(log n)_  |
| `MinHeap.has(heapArray, item, equal?)`                        | boolean          | Linear search for `item` by `equal`.                                                                                                                      |    _O(n)_    |
| `MinHeap.findIndex(heapArray, item, equal?)`                  | number           | Return the index of `item` (or -1).                                                                                                                       |    _O(n)_    |
| `MinHeap.remove(heapArray, item, less?, equal?)`              | array            | Remove `item` (first match by `equal`) and re-heapify.                                                                                                    |    _O(n)_    |
| `MinHeap.removeByIndex(heapArray, index, less?)`              | array            | Remove element at `index` and re-heapify. **Out-of-range index returns the array unchanged.**                                                             |  _O(log n)_  |
| `MinHeap.replace(heapArray, item, newItem, less?, equal?)`    | array            | Replace `item` (first match by `equal`) with `newItem` and re-heapify.                                                                                    |    _O(n)_    |
| `MinHeap.replaceByIndex(heapArray, index, newItem, less?)`    | array            | Replace element at `index` with `newItem` and re-heapify. **Out-of-range index returns the array unchanged.**                                             |  _O(log n)_  |
| `MinHeap.updateByIndex(heapArray, index, isDecreased, less?)` | array            | Restore heap order after mutating the element at `index`. `isDecreased: true` sifts up; `false` sifts down. **Out-of-range returns the array unchanged.** |  _O(log n)_  |

The mutating statics (`build` / `push` / `pop` / `replaceTop` / `remove*` / `replace*` / `updateByIndex` / `sort`) all modify `heapArray` in place; the array reference is returned for chaining.

## Exports

`MinHeap` is the default export.
