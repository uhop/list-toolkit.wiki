This module provides an adapter for a list so it can be used with a queue-like interface.
See the [Wikipedia's Queue](https://en.wikipedia.org/wiki/Queue_(abstract_data_type))
article for more information.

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
  * *O(n)* - linear time proportional to the cache size
  * *O(log n)* - logarithmic time
  * *O(k)* - linear time proportional to the argument size

</details></p>

# [queue.js](https://github.com/uhop/list-toolkit/blob/master/src/queue.js)

This module provides an adapter for a list so it can be used with a queue-like interface.
By default it uses [ValueList](./DLL:-lists#class-valuelist):

```js
import Queue from 'list-toolkit/queue.js';

const queue = new Queue();
```

The following properties are available:

| Member | Return type | Description | *O* |
|------|-----------|-----|:-----:|
| `constructor(underlyingList = new ValueList())` | `this` | constructs a new `Queue` | *O(k)* |
| `isEmpty()` | boolean | checks if the queue is empty | *O(1)* |
| `size` | number | the queue's size | *O(1)* |
| `top` | value or `undefined` | the queue's top element | *O(1)* |
| `peek()` | value or `undefined` | the queue's top element | *O(1)* |
| `add(value)` | `this` | add an element to the queue | *O(1)* |
| `push(value)` | `this` | an alias for `add(value)` | *O(1)* |
| `pushBack(value)` | `this` | an alias for `add(value)` | *O(1)* |
| `enqueue(value)` | `this` | an alias for `add(value)` | *O(1)* |
| `remove()` | value or `undefined` | remove and return the queue's top element | *O(1)* |
| `pop()` | value or `undefined` | an alias for `remove()` | *O(1)* |
| `popFront()` | value or `undefined` | an alias for `remove()` | *O(1)* |
| `dequeue()` | value or `undefined` | an alias for `remove()` | *O(1)* |
| `addValues(values)` | `this` | add an array of elements to the queue | *O(k)* |
| `clear()` | `this` | remove all elements from the queue | *O(1)* |
| `[Symbol.iterator]()` | iterator | return the default iterator starting from the first element | *O(1)* |
| `getReverseIterator()` | iterator | return the reverse iterator starting from the last element | *O(1)* |

