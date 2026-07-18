Key/value caches that amortize expensive computations using various eviction heuristics. A decorator for caching function/method/getter results is described at the end.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `capacity` - the capacity of the cache.
  - `node` - a node object in the list
  - `key` - a key
  - `value` - a value
  - `iterator` - an [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator) instance or an object with an iterator/iterable protocol
  - `object` - an object to be decorated
  - `prop` - a property of `object`, either a string or a symbol.
  - `fn` - a function
  - `cache` - a cache object
- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(n)_ - linear time proportional to the cache size
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [cache.js](https://github.com/uhop/list-toolkit/blob/master/src/cache.js)

User-facing module. Re-exports everything from `cache/cache-lru.js`; default export is `CacheLRU`. Also exports `cacheDecorator()` (defaults to `CacheLRU`).

```js
import {Cache, cacheDecorator} from 'list-toolkit/cache.js';

class ComplexCalculations {
  static factorial(n) {
    if (n <= 1) return 1;
    return n * ComplexCalculations.factorial(n - 1);
  }
  static fibonacci(n) {
    if (n <= 1) return 1;
    return ComplexCalculations.fibonacci(n - 1) + ComplexCalculations.fibonacci(n - 2);
  }
}

cacheDecorator(ComplexCalculations, 'factorial', new Cache(100));
cacheDecorator(ComplexCalculations, 'fibonacci');
```

# [cache/cache-lru.js](https://github.com/uhop/list-toolkit/blob/master/src/cache/cache-lru.js)

`CacheLRU` — least recently used (LRU) eviction:

```js
import CacheLRU from 'list-toolkit/cache/cache-lru.js';

const cache = new CacheLRU(100);
```

## Class `CacheLRU`

Base class for all caches. Methods:

| Member                       | Return type          | Description                                                                            |  _O_   |
| ---------------------------- | -------------------- | -------------------------------------------------------------------------------------- | :----: |
| `constructor(capacity = 10)` | `this`               | create a new cache; accepts a number or `{capacity}` options object                    | _O(1)_ |
| `capacity`                   | `number`             | capacity of the cache                                                                  | _O(1)_ |
| `isEmpty`                    | `boolean`            | true if the cache is empty                                                             | _O(1)_ |
| `size`                       | `number`             | number of elements in the cache                                                        | _O(1)_ |
| `has(key)`                   | `boolean`            | true if the cache contains an element with the specified key                           | _O(1)_ |
| `find(key)`                  | value or `undefined` | look up a value by key (marks as recently used)                                        | _O(1)_ |
| `get(key)`                   | value or `undefined` | alias for `find(key)`                                                                  | _O(1)_ |
| `peek(key)`                  | value or `undefined` | look up a value **without side effects** (no promotion/counting/marking; all policies) | _O(1)_ |
| `remove(key)`                | `this`               | remove an element with the specified key                                               | _O(1)_ |
| `delete(key)`                | `this`               | alias for `remove(key)`                                                                | _O(1)_ |
| `register(key, value)`       | `this`               | register a value with the specified key                                                | _O(1)_ |
| `add(key, value)`            | `this`               | alias for `register(key, value)`                                                       | _O(1)_ |
| `set(key, value)`            | `this`               | alias for `register(key, value)`                                                       | _O(1)_ |
| `evict()`                    | `this`               | evict one entry per the cache's policy                                                 | _O(1)_ |
| `setCapacity(capacity)`      | `this`               | change the capacity, evicting down until the cache fits                                | _O(k)_ |
| `clear()`                    | `this`               | clear the cache                                                                        | _O(1)_ |
| `[Symbol.iterator]()`        | iterator             | an iterator over the cached values                                                     | _O(1)_ |
| `getReverseIterator()`       | iterator             | an iterator over the cached values in reverse order                                    | _O(1)_ |

### Notes on properties and methods

Internally uses a doubly linked value list and a `Map`. When full, the least recently used entry is evicted.

`find(key)` marks the entry as most recently used. `has(key)` does not. `register(key, value)` evicts if at capacity.

Iterators yield `{key, value}` pairs — most recently used first (reverse: oldest first).

## Exports

`CacheLRU` is the default export.

# [cache/cache-fifo.js](https://github.com/uhop/list-toolkit/blob/master/src/cache/cache-fifo.js)

`CacheFIFO` — first-in, first-out eviction:

```js
import CacheFIFO from 'list-toolkit/cache/cache-fifo.js';

const cache = new CacheFIFO(100);
```

## Class `CacheFIFO`

Same API as `CacheLRU`. Evicts the oldest entry. Iterators yield `{key, value}` — oldest first.

# [cache/cache-lfu.js](https://github.com/uhop/list-toolkit/blob/master/src/cache/cache-lfu.js)

`CacheLFU` — least frequently used (LFU) eviction:

```js
import CacheLFU from 'list-toolkit/cache/cache-lfu.js';

const cache = new CacheLFU(100);
```

## Class `CacheLFU`

Same API as `CacheLRU`. Exact LFU built on ascending frequency buckets (lists of lists); all operations are _O(1)_. Eviction removes the least recently used entry among the least frequently used. Node values are `{key, value, counter}`. `find(key)` increments the counter; `has(key)` does not.

Iterators yield `{key, value, counter}` in ascending frequency order; the reverse iterator yields descending.

Additional methods:

| Member                            | Return type | Description    |  _O_   |
| --------------------------------- | ----------- | -------------- | :----: |
| `resetCounters(initialValue = 1)` | `this`      | reset counters | _O(n)_ |

`resetCounters()` prevents counter overflow in long-running caches without clearing entries.

# [cache/cache-random.js](https://github.com/uhop/list-toolkit/blob/master/src/cache/cache-random.js)

`CacheRandom` — random eviction:

```js
import CacheRandom from 'list-toolkit/cache/cache-random.js';

const cache = new CacheRandom(100);
```

## Class `CacheRandom`

Same API as `CacheLRU`. Evicts a random entry using an id-based heap. Node values are `{key, value, id}`.

Iterators yield `{key, value, id}` in no guaranteed order.

Additional methods:

| Member       | Return type | Description    |  _O_   |
| ------------ | ----------- | -------------- | :----: |
| `resetIds()` | `this`      | regenerate ids | _O(n)_ |

`resetIds()` prevents id overflow in long-running caches without clearing entries.

# [cache/cache-slru.js](https://github.com/uhop/list-toolkit/blob/master/src/cache/cache-slru.js)

`CacheSLRU` — segmented LRU (scan-resistant):

```js
import CacheSLRU from 'list-toolkit/cache/cache-slru.js';

const cache = new CacheSLRU(100, 80); // capacity, protected-segment capacity
// or: new CacheSLRU({capacity: 100, protectedCapacity: 80})
```

## Class `CacheSLRU`

Same API as `CacheLRU` plus `protectedCapacity` and `protectedSize` properties. New entries land in a **probationary** segment; a hit promotes an entry into the **protected** segment (default capacity: 80% of the total, clamped to `[1, capacity]`); protected overflow demotes its LRU entry back to probation. Eviction takes the probationary LRU first and falls back to the protected LRU only when probation is empty — so one-shot scans churn through probation and never displace proven-hot entries.

Node values are `{key, value, protected}`. Iterators yield probationary entries first (MRU → LRU), then protected.

# [cache/cache-clock.js](https://github.com/uhop/list-toolkit/blob/master/src/cache/cache-clock.js)

`CacheClock` — CLOCK / second-chance eviction:

```js
import CacheClock from 'list-toolkit/cache/cache-clock.js';

const cache = new CacheClock(100);
```

## Class `CacheClock`

Same API as `CacheLRU`. Reads (`find`/`get`) only set a **reference bit** — the cheapest possible read path, with no list bookkeeping at all. On eviction a hand sweeps the circular ring: entries referenced since the hand's last pass get a second chance (bit cleared), and the first unreferenced entry is evicted — approximating LRU at FIFO cost. Eviction is _O(1)_ amortized.

Node values are `{key, value, ref}`. Iterators yield entries in ring order (no time ordering).

# [cache/decorator.js](https://github.com/uhop/list-toolkit/blob/master/src/cache/decorator.js)

Helpers to decorate functions, methods, and getters with a cache:

```js
import {decorateFn, decorateMethod, decorate, getCache} from 'list-toolkit/cache/decorator.js';
```

Exported functions:

| Function                              | Return type          | Description                 |  _O_   |
| ------------------------------------- | -------------------- | --------------------------- | :----: |
| `decorateFn(fn, cache)`               | function             | decorate a function         | _O(1)_ |
| `decorateMethod(object, prop, cache)` | function             | decorate a method           | _O(1)_ |
| `decorate(object, prop, cache)`       | function             | decorate a property         | _O(1)_ |
| `getCache(object, prop)`              | cache or `undefined` | get the cache of a property | _O(1)_ |

All `decorateXXX()` functions return a wrapper with `.fn` (original) and `.cache` properties.

- `decorateFn()` — wraps a standalone function; use the returned wrapper.
- `decorateMethod()` — decorates a function value on an object.
- `decorate()` — decorates a property (function or getter) on an object.
- `getCache()` — retrieves the cache from a decorated property (`undefined` if not decorated).

## Exports

All methods described above are exported. `decorate()` is exported as the default export.
