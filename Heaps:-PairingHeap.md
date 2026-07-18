Node-based [pairing heap](https://en.wikipedia.org/wiki/Pairing_heap) — the practical winner of the merge-heap family: _O(1)_ `push` and `merge`, _O(log n)_ amortized `pop`, and **decrease-key by node handle** — `push()` returns the node, and `update(node, true)` restores the heap in _O(1)_ amortized after the value got smaller.

See also: [LeftistHeap](./Heaps:-LeftistHeap) and [SkewHeap](./Heaps:-SkewHeap) — the other merge heaps (no handle operations); [IndexedHeap](./Heaps:-IndexedHeap) — array-based handles with honest O(1) membership; [MinHeap](./Heaps:-MinHeap) — the fastest general-purpose choice when merge and handles are not needed.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - an object with optional properties: `less` and `compare`:
    - `less(a, b)` - a function prototyped as `a < b` (the default)
    - `compare(a, b)` - a standard comparison function. If specified, it overrides `less`.
  - `value` - the value to be stored in the heap
  - `node` - a `PairingHeapNode` handle returned by `push()`
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(n)_ - linear time proportional to the heap size
  - _O(log n)_ - amortized logarithmic time
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [heap/pairing-heap.js](https://github.com/uhop/list-toolkit/blob/master/src/heap/pairing-heap.js)

Implementation of `PairingHeap`.

```js
import PairingHeap from 'list-toolkit/heap/pairing-heap.js';

const heap = new PairingHeap({less: (a, b) => a.deadline < b.deadline});
const node = heap.push({deadline: 150});

// reschedule earlier: mutate, then decrease-key — O(1) amortized
node.value.deadline = 42;
heap.update(node, true);

// cancel: remove by handle — O(log n) amortized
heap.remove(node);
```

## Class `PairingHeapNode`

The handle returned by `push()`. Properties: `value` (public — mutate it, then call `update`), `child`, `sibling`, `prev` (previous sibling, or the parent for a leftmost child; `null` for the root).

## Class `PairingHeap`

Methods:

| Member                                 | Return type   | Description                                                     |    _O_     |
| -------------------------------------- | ------------- | --------------------------------------------------------------- | :--------: |
| `constructor(options = null, ...args)` | `this`        | create a new heap merging in heaps (drained) / iterables        |            |
| `root`                                 | node \| null  | the root node of the pairing tree                               |   _O(1)_   |
| `size`                                 | number        | the heap's size (kept in sync by mutators)                      |   _O(1)_   |
| `length`                               | number        | alias getter for `size`                                         |   _O(1)_   |
| `isEmpty`                              | truthy/falsy  | checks if the heap is empty                                     |   _O(1)_   |
| `top`                                  | any           | the heap's top element                                          |   _O(1)_   |
| `peek()`                               | any           | the heap's top element                                          |   _O(1)_   |
| `push(value)`                          | node          | add an element; **returns the node handle**                     |   _O(1)_   |
| `pop()`                                | any           | remove and return the heap's top element                        | _O(log n)_ |
| `pushPop(value)`                       | any           | add an element and remove and return the top element            | _O(log n)_ |
| `replaceTop(value)`                    | any           | return the top element and add a new element                    | _O(log n)_ |
| `update(node, isDecreased?)`           | `this`        | restore the heap after mutating `node.value`                    | see notes  |
| `remove(node)`                         | `this`        | remove an element by handle                                     | _O(log n)_ |
| `clear()`                              | `this`        | remove all elements (outstanding handles become invalid)        |   _O(1)_   |
| `merge(...args)`                       | `this`        | merge heaps (_O(1)_ each, drained) and/or iterables (pushed)    |   _O(k)_   |
| `clone()`                              | `PairingHeap` | create a deep copy (new nodes — old handles stay with original) |   _O(n)_   |

### Notes on properties and methods

**Handles**: `push()` returns the `PairingHeapNode` — keep it to `update`/`remove` that element later, the same way list methods return `Ptr`s. Handles are owned by the heap that returned them: passing a node from another heap, or one already popped, is undefined behavior (no membership validation — use [IndexedHeap](./Heaps:-IndexedHeap) when honest _O(1)_ `has()` matters).

**`update(node, isDecreased?)`**: after mutating `node.value`, pass `isDecreased = true` when the value got _smaller_ — the classic decrease-key, _O(1)_ amortized (cut + meld, the subtree rides along). Omit it (or pass `false`) for the general case — _O(log n)_ amortized (the node's children are re-paired and re-melded), correct in both directions.

`merge()` melds each `PairingHeap` argument in _O(1)_ and drains it; iterables are pushed value by value. This is the cheapest merge in the family (leftist: _O(log n)_; skew: _O(log n)_ amortized).

**Auxiliary space**: the two-pass pairing in `pop()` (and the re-pairing paths of `update()`/`remove()`) is _O(1)_ — pass 1 chains pair winners in reverse through their momentarily-free `sibling` pointers, so no transient array is needed regardless of the root's child count.

Benchmarked (10k push+pop cycle, 2026-07-18, `bench/bench-heaps.js`): PairingHeap 2.60ms, SkewHeap 1.91ms (fastest of the node-based trio since its merge went iterative), LeftistHeap 3.88ms; array-based MinHeap 0.97ms remains the general-purpose choice when merge and handles are not needed. PairingHeap keeps the _O(1)_ meld and the handle operations the skew heap lacks.

### Static methods

| Member                              | Return type   | Description                    |  _O_   |
| ----------------------------------- | ------------- | ------------------------------ | :----: |
| `PairingHeap.from(values, options)` | `PairingHeap` | create a heap from an iterable | _O(k)_ |

## Exports

`PairingHeap` is the default export. `PairingHeap` and `PairingHeapNode` are also exported by name.
