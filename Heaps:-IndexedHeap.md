Array-based binary min-heap that stores each element's position **on the element itself** under a configurable property name — the same intrusive technique node-based lists use for links, applied to a heap. The payoff: _O(1)_ `has()`/`findIndex()` and _O(log n)_ `remove()`/`update()`/`replace()` by handle, with no scans — a priority queue with efficient reschedule and cancel.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - an object with optional properties:
    - `less(a, b)` - a function prototyped as `a < b` (the default)
    - `compare(a, b)` - a function prototyped as `a - b`. See [Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) for more info. Default: `null`.
      - If specified, it overrides `less`.
    - `indexName` - property name (string or symbol) used to store the heap index on elements. Default: `'heapIndex'`.
  - `value` - the element to be stored in the heap. **Must be an object** — the heap writes the index property on it.
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(log n)_ - logarithmic time
  - _O(n)_ - linear time
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [heap/indexed-heap.js](https://github.com/uhop/list-toolkit/blob/master/src/heap/indexed-heap.js)

Implementation of `IndexedHeap`.

```js
import IndexedHeap from 'list-toolkit/heap/indexed-heap.js';

const heap = new IndexedHeap({less: (a, b) => a.deadline < b.deadline});
const task = {deadline: 150, run: () => {}};
heap.push(task);

// reschedule: mutate the priority, then update by handle — O(log n), no scan
task.deadline = 42;
heap.update(task);

// cancel: remove by handle — O(log n), no scan
heap.remove(task);
```

## Class `IndexedHeap`

Methods:

| Member                          | Return type            | Description                                                            |     _O_      |
| ------------------------------- | ---------------------- | ---------------------------------------------------------------------- | :----------: |
| `constructor(options, ...args)` | `IndexedHeap`          | Create a new heap merging in heaps/arrays/iterables.                   |    _O(k)_    |
| `array`                         | array                  | The underlying array (a valid binary heap).                            |    _O(1)_    |
| `length`                        | number                 | The number of elements.                                                |    _O(1)_    |
| `size`                          | number                 | The number of elements. An alias of `length`.                          |    _O(1)_    |
| `isEmpty`                       | truthy/falsy           | Checks if the heap is empty.                                           |    _O(1)_    |
| `top`                           | element \| `undefined` | The minimum element.                                                   |    _O(1)_    |
| `peek()`                        | element \| `undefined` | The minimum element. An alias of `top`.                                |    _O(1)_    |
| `indexName`                     | string \| symbol       | Property name storing the heap index on elements.                      |    _O(1)_    |
| `findIndex(value)`              | number                 | The element's position, or `-1` if not in this heap.                   |    _O(1)_    |
| `has(value)`                    | boolean                | Check if the element is in this heap.                                  |    _O(1)_    |
| `push(value)`                   | `this`                 | Add an element.                                                        |  _O(log n)_  |
| `pop()`                         | element \| `undefined` | Remove and return the minimum element.                                 |  _O(log n)_  |
| `pushPop(value)`                | element                | Push, then pop — optimized single sift.                                |  _O(log n)_  |
| `replaceTop(value)`             | element \| `undefined` | Replace the minimum, re-heapify.                                       |  _O(log n)_  |
| `update(value, isDecreased?)`   | `this`                 | Re-heapify after mutating an element's priority (by handle).           |  _O(log n)_  |
| `updateTop()`                   | `this`                 | Re-heapify after mutating the top element.                             |  _O(log n)_  |
| `siftFrom(index)`               | `this`                 | Restore the heap property at `index` (direction detected).             |  _O(log n)_  |
| `remove(value)`                 | `this`                 | Remove an element by handle.                                           |  _O(log n)_  |
| `removeByIndex(index)`          | `this`                 | Remove the element at an index.                                        |  _O(log n)_  |
| `replace(value, newValue)`      | `this`                 | Replace an element by handle, re-heapify.                              |  _O(log n)_  |
| `replaceByIndex(index, value)`  | `this`                 | Replace the element at an index, re-heapify.                           |  _O(log n)_  |
| `merge(...args)`                | `this`                 | Merge heaps/arrays/iterables, rebuild. **Heap arguments are drained.** |    _O(n)_    |
| `build()`                       | `this`                 | Heapify `array` in place, restamp all indices.                         |    _O(n)_    |
| `clear()`                       | `this`                 | Clear the heap.                                                        |    _O(1)_    |
| `releaseSorted()`               | array                  | Heap-sort in place (reverse `less` order), detach and return.          | _O(n log n)_ |
| `make(...args)`                 | `IndexedHeap`          | Create a new heap with the same options.                               |    _O(k)_    |

Static members:

| Member                  | Return type   | Description                                                  |  _O_   |
| ----------------------- | ------------- | ------------------------------------------------------------ | :----: |
| `from(values, options)` | `IndexedHeap` | Create a heap from an iterable (an array is adopted). Floyd. | _O(k)_ |
| `defaults`              | object        | Default `{less, equal, compare, indexName}` options.         | _O(1)_ |

### Notes on properties and methods

**Elements must be objects.** The heap writes its position onto each element under `indexName` and sets it to `-1` when the element leaves the heap. The index property is bookkeeping — treat it as owned by the heap.

**The same object can live in several heaps at once** — give each heap its own `indexName` (string or symbol), exactly like lists use custom link names. A symbol keeps the bookkeeping invisible to `JSON.stringify` and enumeration.

`update(value, isDecreased?)`: after mutating an element's priority, call `update` to restore the heap. Pass `isDecreased = true`/`false` when the direction is known (skips one comparison); omit it to auto-detect. This is the classic _decrease-key_ — the operation that turns a heap into a practical timer/priority queue with rescheduling (compare [MinHeap](./Heaps:-MinHeap)'s `updateByIndex`, which needs an _O(n)_ scan to locate the element first).

`merge()` **drains** heap arguments — an element tracks exactly one position per index name, so elements _move_ rather than being shared. Arrays/iterables passed to `merge` are copied as element sources. The concatenation transiently duplicates the combined storage — _O(n + k)_ peak auxiliary space.

There is deliberately **no `clone()`**: two heaps cannot both track the same elements under one index name.

`releaseSorted()` matches [MinHeap](./Heaps:-MinHeap)'s semantics: the returned array is sorted in reverse `less` order; the heap becomes empty and all indices are reset.

## Exports

`IndexedHeap` is the default export and is also exported by name.
