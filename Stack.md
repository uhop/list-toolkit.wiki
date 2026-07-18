[Stack](<https://en.wikipedia.org/wiki/Stack_(abstract_data_type)>) adapter over any list.

<p><details>
<summary>Legend for tables</summary>

- **API**
  - `value` - the value to be stored in the stack
  - `values` - an iterable that provides values
  - `iterator` - an [Iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Iterator) instance or an object with an iterator/iterable protocol

- **Complexity**
  - _O_ - complexity of an operation
  - _O(1)_ - constant time
  - _O(n)_ - linear time proportional to the stack size
  - _O(k)_ - linear time proportional to the argument size

</details></p>

# [stack.js](https://github.com/uhop/list-toolkit/blob/master/src/stack.js)

Stack adapter; defaults to [ValueList](./DLL:-lists#class-valuelist):

```js
import Stack from 'list-toolkit/stack.js';

const stack = new Stack();
```

## Class `Stack`

Methods:

| Member                                    | Return type             | Description                                                  |  _O_   |
| ----------------------------------------- | ----------------------- | ------------------------------------------------------------ | :----: |
| `constructor(underlyingList = ValueList)` | `this`                  | constructs a new `Stack`                                     | _O(1)_ |
| `isEmpty`                                 | boolean                 | checks if the stack is empty                                 | _O(1)_ |
| `size`                                    | number                  | the stack's size                                             | _O(1)_ |
| `list`                                    | list                    | the underlying list                                          | _O(1)_ |
| `top`                                     | value or `undefined`    | the stack's top element                                      | _O(1)_ |
| `peek()`                                  | value or `undefined`    | the stack's top element                                      | _O(1)_ |
| `push(value)`                             | `this`                  | push an element onto the stack                               | _O(1)_ |
| `pushFront(value)`                        | `this`                  | an alias for `push(value)`                                   | _O(1)_ |
| `add(value)`                              | `this`                  | an alias for `push(value)`                                   | _O(1)_ |
| `pop()`                                   | value or `undefined`    | remove and return the stack's top element                    | _O(1)_ |
| `remove()`                                | value or `undefined`    | an alias for `pop()`                                         | _O(1)_ |
| `pushValues(values)`                      | `this`                  | push values onto the stack sequentially                      | _O(k)_ |
| `addValues(values)`                       | `this`                  | an alias for `pushValues(values)`                            | _O(k)_ |
| `clear()`                                 | `this`                  | remove all elements from the stack                           | _O(1)_ |
| `[Symbol.iterator]()`                     | iterator                | return the default iterator starting from the top element    | _O(1)_ |
| `getReverseIterator()`                    | iterator or `undefined` | return the reverse iterator starting from the bottom element | _O(1)_ |

Static members:

| Member                          | Return type | Description                                              |  _O_   |
| ------------------------------- | ----------- | -------------------------------------------------------- | :----: |
| `from(values, underlyingList?)` | `Stack`     | create a stack from an iterable (last value ends on top) | _O(k)_ |

### Notes on properties and methods

Constructor accepts a list instance (adopted; a non-empty one triggers _O(n)_ size initialization) or a list class (instantiated).

`top`/`peek()` return `front.value`. For node-based lists, access the node directly via `list.front`.

`push()`/`pop()` delegate to `pushFront()`/`popFront()`. For SLL, `getReverseIterator()` returns `undefined`.

Naming follows the toolkit-wide [API conventions](./API-conventions).

## Exports

`Stack` is the default export.
