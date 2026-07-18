[Unrolled linked list](https://en.wikipedia.org/wiki/Unrolled_linked_list) for values — chunked arrays strung on a doubly linked chain: one allocation per `chunkSize` values instead of one per value, chunk-contiguous memory for fast iteration, and **no growth copies** — values never move once placed. Measured ~2.6× faster than [ValueList](./DLL:-lists#class-valuelist) on a fill+iterate+drain pipeline.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - an object with optional properties:
    - `chunkSize` - value slots per chunk. Default: `64`.
  - `value` - the value to be stored in the list
  - `values` - an iterable that provides values
  - `iterator` - an [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator) instance or an object with an iterator/iterable protocol
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time (amortized for pushes that open a chunk)
  - _O(n)_ - linear time proportional to the list size
  - _O(n/c)_ - linear in the number of chunks (`c` = `chunkSize`)
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [unrolled-list.js](https://github.com/uhop/list-toolkit/blob/master/src/unrolled-list.js)

Implementation of `UnrolledList`:

```js
import UnrolledList from 'list-toolkit/unrolled-list.js';

const pipeline = new UnrolledList();
for (const item of source) pipeline.push(item); // one allocation per 64 values
for (const item of pipeline) process(item); //     chunk-contiguous iteration
while (!pipeline.isEmpty) sink(pipeline.shift());
```

## Class `UnrolledList`

Methods:

| Member                    | Return type          | Description                                                  |   _O_    |
| ------------------------- | -------------------- | ------------------------------------------------------------ | :------: |
| `constructor(options)`    | `this`               | constructs a new `UnrolledList`                              |  _O(1)_  |
| `isEmpty`                 | boolean              | checks if the list is empty                                  |  _O(1)_  |
| `size`                    | number               | the number of values (tracked — no walk)                     |  _O(1)_  |
| `chunkSize`               | number               | value slots per chunk                                        |  _O(1)_  |
| `front`                   | value or `undefined` | the first value                                              |  _O(1)_  |
| `back`                    | value or `undefined` | the last value                                               |  _O(1)_  |
| `peekFront()`             | value or `undefined` | the first value                                              |  _O(1)_  |
| `peekBack()`              | value or `undefined` | the last value                                               |  _O(1)_  |
| `at(index)`               | value or `undefined` | random access from the nearer end; negative counts from back | _O(n/c)_ |
| `pushFront(value)`        | `this`               | add a value at the front                                     |  _O(1)_  |
| `unshift(value)`          | `this`               | an alias for `pushFront(value)`                              |  _O(1)_  |
| `addFront(value)`         | `this`               | an alias for `pushFront(value)`                              |  _O(1)_  |
| `pushBack(value)`         | `this`               | add a value at the back                                      |  _O(1)_  |
| `push(value)`             | `this`               | an alias for `pushBack(value)`                               |  _O(1)_  |
| `add(value)`              | `this`               | an alias for `pushBack(value)`                               |  _O(1)_  |
| `addBack(value)`          | `this`               | an alias for `pushBack(value)`                               |  _O(1)_  |
| `popFront()`              | value or `undefined` | remove and return the first value                            |  _O(1)_  |
| `shift()`                 | value or `undefined` | an alias for `popFront()`                                    |  _O(1)_  |
| `removeFront()`           | value or `undefined` | an alias for `popFront()`                                    |  _O(1)_  |
| `popBack()`               | value or `undefined` | remove and return the last value                             |  _O(1)_  |
| `pop()`                   | value or `undefined` | an alias for `popBack()`                                     |  _O(1)_  |
| `removeBack()`            | value or `undefined` | an alias for `popBack()`                                     |  _O(1)_  |
| `pushValuesFront(values)` | `this`               | add values at the front (they end up reversed)               |  _O(k)_  |
| `pushValuesBack(values)`  | `this`               | add values at the back                                       |  _O(k)_  |
| `clear()`                 | `this`               | remove all values                                            |  _O(1)_  |
| `[Symbol.iterator]()`     | iterator             | return the default iterator starting from the first value    |  _O(1)_  |
| `getReverseIterator()`    | iterator             | return the reverse iterator starting from the last value     |  _O(1)_  |

Static members:

| Member                  | Return type    | Description                    |  _O_   |
| ----------------------- | -------------- | ------------------------------ | :----: |
| `from(values, options)` | `UnrolledList` | create a list from an iterable | _O(k)_ |

### Notes on properties and methods

**Front/back operations and iteration only** — this is the _pipeline_ container. It deliberately has no mid-sequence surgery, no pointers, and no node identity: for those use the regular [lists](./DLL:-lists); for bounded keep-last-N semantics use [RingBuffer](./RingBuffer).

**Chunks are mini two-ended arrays**: values fill from the appropriate end and never move afterwards. Popped slots are cleared, so drained chunks never pin dead references. A chunk opened by `pushFront` fills front-down and one opened by `pushBack` fills back-up, so alternating end-pushes can leave chunks partially filled — the classic unrolled-list trade, bounded by one chunk per end.

**Where it sits** (measured on `bench/bench-unrolled.js`, 2026-07-18, fill 10k + iterate + drain): UnrolledList 253μs vs ValueList 668μs (~2.6×) and `Array` 640μs (`shift` hurts it); [RingBuffer](./RingBuffer) 205μs stays the outright throughput champion. Choose the unrolled list when the pipeline is **unbounded and spiky** — a ring buffer doubles-and-copies on growth, while unrolled growth is incremental (one chunk at a time) with no copying, giving flatter latency; choose the ring when capacity is known or growth spikes are acceptable.

## Exports

`UnrolledList` is the default export and is also exported by name.
