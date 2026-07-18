Hashed [timing wheel](https://en.wikipedia.org/wiki/Timing_wheel) (Varghese &amp; Lauck) — _O(1)_ `schedule`, `cancel`, and `reschedule` with _O(1)_ amortized cost per timer per tick. The wheel keeps **logical time**: the caller drives the clock by calling `tick()`/`advance()` from its own time source (an interval, a game loop, a simulation), which keeps the structure runtime-agnostic and fully testable.

See also: [IndexedHeap](./Heaps:-IndexedHeap) / [MinHeap](./Heaps:-MinHeap) — heap-based scheduling with exact arbitrary priorities and no tick driving; [Choosing a data structure](./Choosing-a-data-structure) for the trade-off discussion.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `options` - an object with optional properties:
    - `slots` - the number of wheel slots. Default: `256` (rounded up to a power of two). More slots mean fewer multi-round timers per revolution.
  - `value` - the payload to be scheduled
  - `entry` - a timer handle returned by `schedule()`
  - `delay` - ticks until due (clamped to ≥ 1 — the soonest a timer can fire is the next tick)
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(n)_ - linear time proportional to the number of pending timers
  - _O(s)_ - linear time proportional to the number of slots

</details></p>

# [timer-wheel.js](https://github.com/uhop/list-toolkit/blob/master/src/timer-wheel.js)

Implementation of `TimerWheel`.

```js
import TimerWheel from 'list-toolkit/timer-wheel.js';

const wheel = new TimerWheel({slots: 1024});

const handle = wheel.schedule(task, 150); // due in 150 ticks — O(1)
wheel.reschedule(handle, 42); //             move it — O(1)
wheel.cancel(handle); //                     cancel — O(1)

// drive the clock from any time source:
setInterval(() => {
  for (const task of wheel.tick()) task.run();
}, 10); // 1 tick = 10ms of resolution
```

## Class `TimerWheel`

Methods:

| Member                     | Return type           | Description                                                     |    _O_     |
| -------------------------- | --------------------- | --------------------------------------------------------------- | :--------: |
| `constructor(options)`     | `this`                | constructs a new `TimerWheel`                                   |   _O(s)_   |
| `size`                     | number                | the number of pending timers                                    |   _O(1)_   |
| `isEmpty`                  | boolean               | checks if no timers are pending                                 |   _O(1)_   |
| `position`                 | number                | the current slot position                                       |   _O(1)_   |
| `currentTick`              | number                | ticks processed since construction                              |   _O(1)_   |
| `schedule(value, delay)`   | entry                 | schedule a payload; **returns the timer handle**                |   _O(1)_   |
| `isScheduled(entry)`       | boolean               | checks if the handle is currently pending                       |   _O(1)_   |
| `cancel(entry)`            | boolean               | cancel a pending timer; `true` if it was pending                |   _O(1)_   |
| `reschedule(entry, delay)` | entry                 | move a timer to a new delay; also revives a fired/cancelled one |   _O(1)_   |
| `remainingTicks(entry)`    | number \| `undefined` | ticks left until the handle fires                               |   _O(1)_   |
| `tick()`                   | array of values       | advance one tick; return payloads that came due                 | amortized  |
| `advance(ticks)`           | array of values       | advance several ticks; return due payloads in firing order      | amortized  |
| `clear()`                  | `this`                | cancel everything (handles become unscheduled)                  | _O(n + s)_ |
| `[Symbol.iterator]()`      | iterator              | iterate pending payloads in wheel-slot order (not time order)   |   _O(1)_   |

### Notes on properties and methods

**Logical time.** The wheel never touches `setTimeout` or `Date` — a tick means whatever the caller wants (10ms, one frame, one simulation step). This is what makes it portable across runtimes and trivially testable; it also means _delays quantize to whole ticks_ — pick the slot count and tick duration to match the needed resolution and horizon (delays longer than `slots` are handled with revolution counting).

**Handles**: `schedule()` returns the entry — keep it for `cancel`/`reschedule`/`remainingTicks`. `isScheduled()` is honest (`slot = -1` marks fired/cancelled entries), and `reschedule()` on a fired or cancelled handle revives it. Handles are owned by the wheel that created them; the entry's bookkeeping properties (`slot`, `rounds`, `next`, `prev`) belong to the wheel. Same-tick timers fire in scheduling order.

**Wheel vs heap** (measured on `bench/bench-timers.js`, 2026-07-17, 10k timers, horizon 1k ticks): schedule + drain everything — TimerWheel 402μs vs [IndexedHeap](./Heaps:-IndexedHeap) 2.12ms (~5×); 100k reschedules — 7.0ms vs 7.4ms (parity). The wheel wins on bulk expiry and O(1) operations; the heap gives exact arbitrary priorities with no tick driving and no resolution quantization. Internally each slot is a node-based [List](./DLL:-lists) using the raw splice/pop primitives — zero allocation per operation.

## Exports

`TimerWheel` is the default export and is also exported by name.
