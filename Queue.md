[Queue](<https://en.wikipedia.org/wiki/Queue_(abstract_data_type)>) adapter over any list.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `value` - the value to be stored in the queue
  - `values` - an iterable that provides values
  - `iterator` - an [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator) instance or an object with an iterator/iterable protocol

- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(n)_ - linear time proportional to the queue size
  - _O(log n)_ - logarithmic time
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [queue.js](https://github.com/uhop/list-toolkit/blob/master/src/queue.js)

Queue adapter; defaults to [ValueList](./DLL:-lists#class-valuelist):

```js
import Queue from 'list-toolkit/queue.js';

const queue = new Queue();
```

## Class `Queue`

Methods:

| Member                                          | Return type             | Description                                                 |  _O_   |
| ----------------------------------------------- | ----------------------- | ----------------------------------------------------------- | :----: |
| `constructor(underlyingList = new ValueList())` | `this`                  | constructs a new `Queue`                                    | _O(k)_ |
| `isEmpty`                                       | boolean                 | checks if the queue is empty                                | _O(1)_ |
| `size`                                          | number                  | the queue's size                                            | _O(1)_ |
| `list`                                          | list                    | the underlying list                                         | _O(1)_ |
| `top`                                           | value or `undefined`    | the queue's top element                                     | _O(1)_ |
| `front`                                         | value or `undefined`    | an alias for `top`                                          | _O(1)_ |
| `peek()`                                        | value or `undefined`    | the queue's top element                                     | _O(1)_ |
| `add(value)`                                    | `this`                  | add an element to the queue                                 | _O(1)_ |
| `push(value)`                                   | `this`                  | an alias for `add(value)`                                   | _O(1)_ |
| `pushBack(value)`                               | `this`                  | an alias for `add(value)`                                   | _O(1)_ |
| `enqueue(value)`                                | `this`                  | an alias for `add(value)`                                   | _O(1)_ |
| `remove()`                                      | value or `undefined`    | remove and return the queue's top element                   | _O(1)_ |
| `pop()`                                         | value or `undefined`    | an alias for `remove()`                                     | _O(1)_ |
| `popFront()`                                    | value or `undefined`    | an alias for `remove()`                                     | _O(1)_ |
| `dequeue()`                                     | value or `undefined`    | an alias for `remove()`                                     | _O(1)_ |
| `addValues(values)`                             | `this`                  | add an array of elements to the queue                       | _O(k)_ |
| `pushValues(values)`                            | `this`                  | an alias for `addValues(values)`                            | _O(k)_ |
| `clear()`                                       | `this`                  | remove all elements from the queue                          | _O(1)_ |
| `[Symbol.iterator]()`                           | iterator                | return the default iterator starting from the first element | _O(1)_ |
| `getReverseIterator()`                          | iterator or `undefined` | return the reverse iterator starting from the last element  | _O(1)_ |

Static members:

| Member                          | Return type | Description                     |  _O_   |
| ------------------------------- | ----------- | ------------------------------- | :----: |
| `from(values, underlyingList?)` | `Queue`     | create a queue from an iterable | _O(k)_ |

Constructor accepts a list instance (DLL or SLL; adopted) or a list class (instantiated); a non-empty instance triggers _O(n)_ size initialization.

`top`/`peek()` return `front.value`. For node-based lists, access the node directly via `list.front`.

`add()`/`remove()` delegate to `pushBack()`/`popFront()`. For SLL, `getReverseIterator()` returns `undefined`.

Alias families (zero-cost, not thunks): `add`/`remove`, `push`/`pop`, `pushBack`/`popFront`, `enqueue`/`dequeue`. Naming follows the toolkit-wide [API conventions](./API-conventions): a queue's `push`/`pop` are its FIFO pipe ends (in at the back, out at the front).

## Exports

`Queue` is the default export.
