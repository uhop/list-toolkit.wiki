This module provides an adapter for a list so it can be used with a queue-like interface.
See the [Wikipedia's Queue](<https://en.wikipedia.org/wiki/Queue_(abstract_data_type)>)
article for more information.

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

This module provides an adapter for a list so it can be used with a queue-like interface.
By default it uses [ValueList](./DLL:-lists#class-valuelist):

```js
import Queue from 'list-toolkit/queue.js';

const queue = new Queue();
```

## Class `Queue`

The following properties are available:

| Member                                          | Return type             | Description                                                 |  _O_   |
| ----------------------------------------------- | ----------------------- | ----------------------------------------------------------- | :----: |
| `constructor(underlyingList = new ValueList())` | `this`                  | constructs a new `Queue`                                    | _O(k)_ |
| `isEmpty`                                       | boolean                 | checks if the queue is empty                                | _O(1)_ |
| `size`                                          | number                  | the queue's size                                            | _O(1)_ |
| `list`                                          | list                    | the underlying list                                         | _O(1)_ |
| `top`                                           | value or `undefined`    | the queue's top element                                     | _O(1)_ |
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
| `clear()`                                       | `this`                  | remove all elements from the queue                          | _O(1)_ |
| `[Symbol.iterator]()`                           | iterator                | return the default iterator starting from the first element | _O(1)_ |
| `getReverseIterator()`                          | iterator or `undefined` | return the reverse iterator starting from the last element  | _O(1)_ |

`constructor(underlyingList)` takes any list (DLL or SLL) as an argument. By default,
it uses [ValueList](./DLL:-lists#class-valuelist).

`underlyingList` can be non-empty. In this case it will be traversed to initialize `size`, which is
an _O(n)_ operation.

`top` and `peek()` is the same code packaged as a getter and as a argument-less function.
They both assume that a front node has the `value` property, which is returned as a result.
All value-based lists satisfy this requirement. If your nodes don't have `value`,
you can always access the node directly with `list.front`.

`add()` and `remove()` use `popFront()` and `pushBack()` respectively. It means that for
value-based lists they operate with values, not nodes. For node-based lists they operate
with nodes.

If the underlying list is SLL, `getReverseIterator()` will return `undefined`.

The implementation supports several traditional queue operation schemas:

- `top` and `peek()`
- `add()` and `remove()`
- `push()` and `pop()`
- `pushBack()` and `popFront()`
- `enqueue()` and `dequeue()`

They are implemented as aliases and do not impose a penalty of thunks.

## Exports

`Queue` is exported as `Queue` and as the default export.
