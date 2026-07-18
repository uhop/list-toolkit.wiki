[Double-ended queue](https://en.wikipedia.org/wiki/Double-ended_queue) adapter over a doubly linked value list — O(1) push/pop/peek at both ends, plus Python-style `rotate()`.

See also: [RingBuffer](./RingBuffer) — the array-backed sibling with the same API; faster on raw throughput, while the list-backed deque keeps stable node identity.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `value` - the value to be stored in the deque
  - `values` - an iterable that provides values
  - `iterator` - an [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator) instance or an object with an iterator/iterable protocol

- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(n)_ - linear time proportional to the deque size
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [deque.js](https://github.com/uhop/list-toolkit/blob/master/src/deque.js)

Deque adapter; defaults to [ValueList](./DLL:-lists#class-valuelist):

```js
import Deque from 'list-toolkit/deque.js';

const deque = new Deque();
deque.pushBack(2).pushBack(3).pushFront(1); // 1, 2, 3
deque.rotate(); // 3, 1, 2
```

## Class `Deque`

Methods:

| Member                                          | Return type             | Description                                                      |       _O_        |
| ----------------------------------------------- | ----------------------- | ---------------------------------------------------------------- | :--------------: |
| `constructor(underlyingList = new ValueList())` | `this`                  | constructs a new `Deque`                                         |      _O(k)_      |
| `isEmpty`                                       | boolean                 | checks if the deque is empty                                     |      _O(1)_      |
| `size`                                          | number                  | the deque's size                                                 |      _O(1)_      |
| `list`                                          | list                    | the underlying list                                              |      _O(1)_      |
| `front`                                         | value or `undefined`    | the first element                                                |      _O(1)_      |
| `back`                                          | value or `undefined`    | the last element                                                 |      _O(1)_      |
| `peekFront()`                                   | value or `undefined`    | the first element                                                |      _O(1)_      |
| `peekBack()`                                    | value or `undefined`    | the last element                                                 |      _O(1)_      |
| `pushFront(value)`                              | `this`                  | add an element at the front                                      |      _O(1)_      |
| `unshift(value)`                                | `this`                  | an alias for `pushFront(value)`                                  |      _O(1)_      |
| `addFront(value)`                               | `this`                  | an alias for `pushFront(value)`                                  |      _O(1)_      |
| `pushBack(value)`                               | `this`                  | add an element at the back                                       |      _O(1)_      |
| `push(value)`                                   | `this`                  | an alias for `pushBack(value)`                                   |      _O(1)_      |
| `add(value)`                                    | `this`                  | an alias for `pushBack(value)`                                   |      _O(1)_      |
| `addBack(value)`                                | `this`                  | an alias for `pushBack(value)`                                   |      _O(1)_      |
| `popFront()`                                    | value or `undefined`    | remove and return the first element                              |      _O(1)_      |
| `shift()`                                       | value or `undefined`    | an alias for `popFront()`                                        |      _O(1)_      |
| `removeFront()`                                 | value or `undefined`    | an alias for `popFront()`                                        |      _O(1)_      |
| `popBack()`                                     | value or `undefined`    | remove and return the last element                               |      _O(1)_      |
| `pop()`                                         | value or `undefined`    | an alias for `popBack()`                                         |      _O(1)_      |
| `removeBack()`                                  | value or `undefined`    | an alias for `popBack()`                                         |      _O(1)_      |
| `pushValuesFront(values)`                       | `this`                  | add values at the front (they end up reversed)                   |      _O(k)_      |
| `pushValuesBack(values)`                        | `this`                  | add values at the back                                           |      _O(k)_      |
| `rotate(n = 1)`                                 | `this`                  | rotate: back → front for positive `n`, front → back for negative | _O(min(k, n−k))_ |
| `clear()`                                       | `this`                  | remove all elements from the deque                               |      _O(1)_      |
| `[Symbol.iterator]()`                           | iterator                | return the default iterator starting from the first element      |      _O(1)_      |
| `getReverseIterator()`                          | iterator or `undefined` | return the reverse iterator starting from the last element       |      _O(1)_      |

Static members:

| Member                          | Return type | Description                     |  _O_   |
| ------------------------------- | ----------- | ------------------------------- | :----: |
| `from(values, underlyingList?)` | `Deque`     | create a deque from an iterable | _O(k)_ |

The constructor accepts a **list instance or a list class** — `new Deque(myList)` adopts, `new Deque(ValueList)` instantiates. The list must be DLL-based (both ends need _O(1)_): `ValueList` qualifies, `ValueSList` does not (`popBack` is _O(n)_ on an SLL). A non-empty list triggers _O(n)_ size initialization.

`rotate(n)` follows Python's `deque.rotate` semantics: `rotate(1)` moves the last element to the front. It rotates in the cheaper direction, so the cost is at most `size / 2` node moves.

The Array-parity aliases (`push`/`pop` at the back, `unshift`/`shift` at the front) make the deque a drop-in for array-based queue idioms without the _O(n)_ `Array.prototype.shift`.

Alias families (zero-cost, not thunks): `pushFront`/`unshift`/`addFront`, `pushBack`/`push`/`add`/`addBack`, `popFront`/`shift`/`removeFront`, `popBack`/`pop`/`removeBack`.

## Exports

`Deque` is the default export.
