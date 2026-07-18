Array-backed double-ended queue on a [circular buffer](https://en.wikipedia.org/wiki/Circular_buffer) — contiguous storage, O(1) operations at both ends, O(1) random access, and no allocation at steady state. Shares the [Deque](./Deque) API, so the two are drop-in replacements for each other; measured ~5× faster than both a plain `Array` and the list-backed deque on steady-state queue churn.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - an object with optional properties:
    - `capacity` - hard bound: pushing onto a full buffer evicts from the opposite end (keep-last-N semantics). Omit for an unbounded, growable buffer.
    - `initialCapacity` - initial slot allocation hint (default 16; rounded up to a power of two).
  - `value` - the value to be stored in the buffer
  - `values` - an iterable that provides values
  - `iterator` - an [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator) instance or an object with an iterator/iterable protocol
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time (amortized for pushes that trigger growth)
  - _O(n)_ - linear time proportional to the buffer size
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [ring-buffer.js](https://github.com/uhop/list-toolkit/blob/master/src/ring-buffer.js)

Implementation of `RingBuffer`:

```js
import RingBuffer from 'list-toolkit/ring-buffer.js';

const queue = new RingBuffer();
queue.push(1).push(2).push(3);
console.log(queue.shift()); // 1 — Array-parity names, without Array.shift's O(n)

const lastFive = new RingBuffer({capacity: 5});
for (let i = 0; i < 100; ++i) lastFive.push(i);
console.log(Array.from(lastFive)); // [95, 96, 97, 98, 99]
```

## Class `RingBuffer`

Methods:

| Member                    | Return type          | Description                                                      |    _O_    |
| ------------------------- | -------------------- | ---------------------------------------------------------------- | :-------: |
| `constructor(options)`    | `this`               | constructs a new `RingBuffer`                                    |  _O(1)_   |
| `isEmpty`                 | boolean              | checks if the buffer is empty                                    |  _O(1)_   |
| `isFull`                  | boolean              | `true` when a bounded buffer reached its capacity                |  _O(1)_   |
| `size`                    | number               | the buffer's size                                                |  _O(1)_   |
| `capacity`                | number               | the hard bound, or `Infinity` when growable                      |  _O(1)_   |
| `front`                   | value or `undefined` | the first element                                                |  _O(1)_   |
| `back`                    | value or `undefined` | the last element                                                 |  _O(1)_   |
| `peekFront()`             | value or `undefined` | the first element                                                |  _O(1)_   |
| `peekBack()`              | value or `undefined` | the last element                                                 |  _O(1)_   |
| `at(index)`               | value or `undefined` | random access; negative counts from the back (like `Array#at`)   |  _O(1)_   |
| `pushFront(value)`        | `this`               | add an element at the front (evicts the back when bounded, full) |  _O(1)_   |
| `unshift(value)`          | `this`               | an alias for `pushFront(value)`                                  |  _O(1)_   |
| `addFront(value)`         | `this`               | an alias for `pushFront(value)`                                  |  _O(1)_   |
| `pushBack(value)`         | `this`               | add an element at the back (evicts the front when bounded, full) |  _O(1)_   |
| `push(value)`             | `this`               | an alias for `pushBack(value)`                                   |  _O(1)_   |
| `add(value)`              | `this`               | an alias for `pushBack(value)`                                   |  _O(1)_   |
| `addBack(value)`          | `this`               | an alias for `pushBack(value)`                                   |  _O(1)_   |
| `popFront()`              | value or `undefined` | remove and return the first element                              |  _O(1)_   |
| `shift()`                 | value or `undefined` | an alias for `popFront()`                                        |  _O(1)_   |
| `removeFront()`           | value or `undefined` | an alias for `popFront()`                                        |  _O(1)_   |
| `popBack()`               | value or `undefined` | remove and return the last element                               |  _O(1)_   |
| `pop()`                   | value or `undefined` | an alias for `popBack()`                                         |  _O(1)_   |
| `removeBack()`            | value or `undefined` | an alias for `popBack()`                                         |  _O(1)_   |
| `pushValuesFront(values)` | `this`               | add values at the front (they end up reversed)                   |  _O(k)_   |
| `pushValuesBack(values)`  | `this`               | add values at the back                                           |  _O(k)_   |
| `rotate(n = 1)`           | `this`               | rotate: back → front for positive `n` (Python semantics)         | see notes |
| `clear()`                 | `this`               | remove all elements (keeps the allocation)                       |  _O(n)_   |
| `[Symbol.iterator]()`     | iterator             | return the default iterator starting from the first element      |  _O(1)_   |
| `getReverseIterator()`    | iterator             | return the reverse iterator starting from the last element       |  _O(1)_   |

Static members:

| Member                  | Return type  | Description                           |  _O_   |
| ----------------------- | ------------ | ------------------------------------- | :----: |
| `from(values, options)` | `RingBuffer` | create a ring buffer from an iterable | _O(k)_ |

### Notes on properties and methods

**Bounded mode** (`{capacity: N}`): pushing onto a full buffer evicts the element at the _opposite_ end — `pushBack` drops the front, `pushFront` drops the back. That makes a bounded ring the natural "keep the last N" sliding window (recent logs, rolling metrics).

**`rotate(n)`** follows Python's `deque.rotate` semantics. When the ring is physically full, rotation is just a head-index shift — _O(1)_; otherwise it moves at most `size / 2` elements.

**RingBuffer vs [Deque](./Deque)** — same API, different trade: the ring is contiguous (cache-friendly, zero allocation at steady state, _O(1)_ `at()`), the list-backed deque keeps **stable node identity** (references into the sequence survive any mutation) and never moves elements on growth. Measured on `bench/bench-queues.js` (2026-07-17): steady-state churn at 1k elements — RingBuffer 135μs vs `Array` 687μs and Deque 694μs per 10k push+shift pairs (~5×); fill+drain 10k — 229μs vs 626–688μs (~3×). Popped slots are cleared, so the ring never pins dead references. Growth transiently holds both the old and new backing arrays — _O(n)_ peak auxiliary space during a doubling.

## Exports

`RingBuffer` is the default export and is also exported by name.
