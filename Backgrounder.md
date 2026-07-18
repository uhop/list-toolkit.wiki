General concepts, analysis, and design decisions behind `list-toolkit`.

# Origin

`list-toolkit` was not designed on paper — it distills techniques repeatedly reinvented across earlier projects:

- **Intrusive lists.** The founding realization: in JavaScript, `next`/`prev` links (or just `next`) can be embedded directly into existing objects, turning them into a list without any separate node objects. With configurable link names, the same object can belong to several lists at once. After serving in several projects, the technique was distilled into this package — it survives as the node-based list family with parametrized link names (see [Parametrization](#parametrization)).
- **The advanced operations ad hoc lists never get.** Ad hoc list implementations stop at push/pop; the rarely implemented machinery — `pushBack()` on a singly linked list, pointers, ranges, in-place splicing — is exactly what makes lists powerful, so this toolkit implements it deliberately (see [Improving SLL](./Concepts:-improving-SLL)).
- **`SplayTree`** earned its place in prior work as a cache and as an entropy reducer for custom compression: splaying keeps frequently encountered nodes near the root, so their encoded paths stay short.
- **`MinHeap`** was born as the priority queue for [time-queues](https://github.com/uhop/time-queues). No existing implementation fit; interim versions used a linear search, then a binary search, until a proper heap was implemented and moved here — `time-queues` now consumes it as its only runtime dependency.
- The remaining containers (caches, `Queue`/`Stack`, more heaps) were added as concrete needs arose — the toolkit grew by extraction from real use, not by checklist.

# Concepts

Lists are linear data structures storing an ordered sequence of nodes. See [Lists](<https://en.wikipedia.org/wiki/List_(abstract_data_type)>).

A non-empty list supports these axioms:

- Order is preserved unless modified.
- There is a first node and a last node (possibly the same).
- Each node links to the next node.
  - **SLL** (singly linked): one link, forward traversal only.
  - **DLL** (doubly linked): two links, forward and backward traversal.
- Nodes can be removed or added.
- The list is either circular (last links back to first) or `null`-terminated.

Definitions used below:

- `list` — a doubly linked list; `slist` — a singly linked list
- `front` / `back` — first / last node
- `next` / `prev` — node link properties
- `node` — a node of type `Node`

Axioms for `null`-terminated lists:

```js
// for an arbitrary node:
node.next === null || node.next instanceof Node;

// for an arbitrary doubly linked list node:
node.next === null || node.next.prev === node;
node.prev === null || node.prev.next === node;

// traverse forwards:
for (let node = list.front; node !== null; node = node.next) {
  // do something with node
}

// traverse backwards for doubly linked lists:
for (let node = list.back; node !== null; node = node.prev) {
  // do something with node
}
```

Circular lists come in two forms: with a sentinel head node (representing the list) or without one (a pointer into the ring).

Axioms for circular lists with head nodes:

```js
// for an arbitrary node:
node.next instanceof Node;

// for an arbitrary doubly linked list node:
node.next.prev === node;
node.prev.next === node;

// traverse forwards:
for (let node = list.front; node !== list; node = node.next) {
  // do something with node
}

// traverse backwards:
for (let node = list.back; node !== list; node = node.prev) {
  // do something with node
}
```

Axioms for circular lists without head nodes:

```js
// for an arbitrary node:
node.next instanceof Node;

// for an arbitrary doubly linked list node:
node.next.prev === node;
node.prev.next === node;

// traverse forwards:
let node = list.front;
do {
  // do something with node
  node = node.next;
} while (node !== list.back);

// traverse backwards:
node = list.back;
do {
  // do something with node
  node = node.prev;
} while (node !== list.front);
```

Circular lists are more efficient — no `null` checks in operations.

# Singly linked lists

_O(1)_ operations:

- Create a list.
- Add a node to the front.
- Add a node to the back (if the list tracks the last node).
- Remove a node from the front.

Forward traversal: _O(n)_.

## Popping a node

Removing an arbitrary node is _O(1)_ given its previous node:

```js
// for null-terminated lists:
const pop = prev => {
  if (!prev) return null;
  const node = prev.next;
  if (!node) return null;
  prev.next = node.next;
  node.next = null;
  return {extracted: node, rest: prev.next};
};

// for circular lists:
const pop = prev => {
  const node = prev.next;
  prev.next = node.next;
  node.next = node;
  return {extracted: node, rest: prev.next};
};
```

## Appending a range

Appending a range to a node is _O(1)_ given its previous node:

```js
// for null-terminated lists:
const appendRange = (target, prevFrom, to) => {
  if (!target || !prevFrom || !to) return null;
  const from = prevFrom.next;
  if (!from) return null;

  // properly extract the range
  prevFrom.next = to.next;

  // append the range
  to.next = target.next;
  target.next = from;

  return target;
};

// for circular lists:
const appendRange = (target, prevFrom, to) => {
  const from = prevFrom.next;

  // properly extract the range
  prevFrom.next = to.next;

  // append the range
  to.next = target.next;
  target.next = from;

  return target;
};
```

All SLL mutations depend on knowing the previous node, which must be tracked externally.

## Appending a list

Given a list as a range `{from, to}`, appending is _O(1)_:

```js
// for null-terminated lists:
const appendListFront = ({from: targetFrom, to: targetTo}, {from, to}) => {
  if (!targetFrom || !targetTo || !from || !to) return null;
  to.next = targetFrom;
  return {from, to: targetTo};
};
const appendListBack = ({from: targetFrom, to: targetTo}, {from, to}) => {
  if (!targetFrom || !targetTo || !from || !to) return null;
  targetTo.next = from;
  return {from: targetFrom, to};
};

// for circular lists:
const appendListFront = ({from: targetFrom, to: targetTo}, {from, to}) => {
  to.next = targetFrom;
  targetTo.next = from;
  return {from, to: targetTo};
};
const appendListBack = ({from: targetFrom, to: targetTo}, {from, to}) => {
  targetTo.next = from;
  to.next = targetFrom;
  return {from: targetFrom, to};
};
```

No previous-node knowledge needed.

# Doubly linked lists

DLLs support all SLL operations plus:

- Add a node to the back.
- Remove a node from the back.

Both forward and backward traversals: _O(n)_.

## Popping a node

Removing an arbitrary node is always _O(1)_:

```js
// for null-terminated lists:
const pop = node => {
  if (!node) return null;
  const next = node.next,
    prev = node.prev;
  if (next) next.prev = prev;
  if (prev) prev.next = next;
  node.next = node.prev = null;
  return {extracted: node, rest: next};
};

// for circular lists:
const pop = node => {
  const next = node.next,
    prev = node.prev;
  next.prev = prev;
  prev.next = next;
  node.next = node.prev = node;
  return {extracted: node, rest: next};
};
```

## Appending a range

Always _O(1)_:

```js
// for null-terminated lists:
const appendRange = (target, from, to) => {
  if (!target || !from || !to) return null;

  // properly extract the range
  const prev = from.prev,
    next = to.next;
  if (prev) prev.next = next;
  if (next) next.prev = prev;

  // append the range
  to.next = target.next;
  target.next = from;
  from.prev = target;

  return target;
};

// for circular lists:
const appendRange = (target, from, to) => {
  // properly extract the range
  from.prev.next = to.next;
  to.next.prev = from.prev;

  // append the range
  to.next = target.next;
  to.next.prev = to;
  target.next = from;
  from.prev = target;

  return target;
};
```

## Appending a list

Given a list as a range `{from, to}`, appending is _O(1)_:

```js
// for null-terminated lists:
const appendListFront = ({from: targetFrom, to: targetTo}, {from, to}) => {
  if (!targetFrom || !targetTo || !from || !to) return null;
  to.next = targetFrom;
  targetFrom.prev = to;
  return {from, to: targetTo};
};
const appendListBack = ({from: targetFrom, to: targetTo}, {from, to}) => {
  if (!targetFrom || !targetTo || !from || !to) return null;
  targetTo.next = from;
  from.prev = targetTo;
  return {from: targetFrom, to};
};

// circular lists can be represented by a (head) node:
const appendListFront = (targetHead, head) => {
  targetHead.prev.next = head;
  head.prev = targetHead.prev;
  targetHead.prev = head;
  head.next = targetHead;
  return head;
};
const appendListBack = (targetHead, head) => {
  appendListFront(targetHead, head);
  return targetHead;
};
```

For circular lists, front and back appends are equivalent.

# Design decisions

## Circular vs. null-terminated lists

Null-terminated (NT) lists require more branching. This toolkit focuses on circular lists.

Conversions between circular and NT lists are provided in `nt-utils.js`.

## Parametrization

Link property names (`next`, `prev`) are configurable — useful when names conflict or when interoperating with other libraries.

Lists accept names via an options object:

- `nextName` — string or symbol for the next link.
- `prevName` — string or symbol for the previous link (DLL only).

These are also exposed as properties:

```js
const list = new List({nextName: 'next', prevName: 'prev'});
const compatibleList = new List(list);
const compatibleSList = new SList(list);
const compatibleExternalList = new ExtList(null, list);

const uniqueList = new List({nextName: Symbol(), prevName: Symbol()});
const compatibleUniqueList = new List(uniqueList);
```

## Node-based vs. value-based lists

Node-based lists inject link properties directly onto your objects — no wrapper nodes needed. The same object can participate in multiple lists using different link names.

Value-based lists wrap values in `ValueNode` objects (with a `value` property) and add convenience operations for adding and iterating over values.

## Doubly linked lists vs. singly linked lists

### The previous node problem

SLLs are more efficient but less flexible. Some algorithms need the previous node, which costs _O(n)_ to find. A **pointer** that tracks the previous node solves this, enabling _O(1)_ insert/remove. See [Improving SLL](./Concepts:-improving-SLL).

### The last node problem

SLLs need the last node for back operations. Finding it costs _O(n)_, so the list should track it explicitly for _O(1)_ access. See [Improving SLL](./Concepts:-improving-SLL).

## Hosted vs. headless lists

**Hosted lists** use a sentinel head node (the list object itself), simplifying iteration and providing persistent state.

**Headless lists** are pointer-like wrappers around an external circular list. The `head` property points to a node, or is `null` when empty.

### Headless SLL

Cannot track the last node or previous nodes efficiently. Operations are restricted to those that remain _O(1)_.

### Headless DLL

No issues with previous or last nodes — circular DLLs provide both naturally.

### Hosted SLL

The list object serves as a circular head node, solving the previous-node problem for the front in _O(1)_ and tracking the last node explicitly.

### Hosted DLL

A sentinel head node simplifies traversal — a trivial `for` loop suffices.

# Implementation details

Provided lists:

- Doubly linked lists:
  - `List` - a hosted list.
  - `ValueList` - a hosted list with support for values.
  - `ExtList` - a headless list.
  - `ExtValueList` - a headless list with support for values.
- Singly linked lists:
  - `SList` - a hosted list.
  - `ValueSList` - a hosted list with support for values.
  - `ExtSList` - a headless list.
  - `ExtValueSList` - a headless list with support for values.

Classification:

- **Node-based**: `List`, `SList`, `ExtList`, `ExtSList`.
- **Value-based**: `ValueList`, `ValueSList`, `ExtValueList`, `ExtValueSList`.
- **Hosted**: `List`, `SList`, `ValueList`, `ValueSList`.
- **Headless**: `ExtList`, `ExtSList`, `ExtValueList`, `ExtValueSList`.

## Pointers

All lists support pointers. Hosted list pointers are rich — _O(1)_ insert/remove. Headless lists are themselves pointer-like; their pointers are mainly for iteration.

## Ranges

Plain objects with `from`, `to`, and optional `list` properties. Iterable in _O(k)_ time.

## Algorithms

Hosted lists provide:

- **Move to front/back** — _O(1)_.
- **Extract range** — _O(1)_.
- **Remove range** — _O(1)_ (optionally disconnect nodes in _O(k)_).
- **Clear** — _O(1)_ (optionally disconnect all in _O(n)_).
- **Reverse** — _O(n)_.
- **Sort** — stable natural merge sort, _O(n log n)_ (_O(n)_ on already-sorted input; _O(log n)_ auxiliary space).
- **Insert sorted / merge sorted** — _O(n)_ insertion into a sorted list; _O(n + m)_ stable merge of two sorted lists.

# Auxiliary classes

Caches (all built on `ValueList` + `Map`, varying eviction policy):

- `CacheLRU` — least-recently-used eviction. Default export of `cache.js`. See [LRU policy](https://en.wikipedia.org/wiki/Cache_replacement_policies#LRU).
- `CacheFIFO` — first-in-first-out eviction.
- `CacheLFU` — least-frequently-used eviction.
- `CacheRandom` — random eviction.

Adapters wrapping a `ValueList` (or `ValueSList`):

- `Queue` — FIFO queue.
- `Stack` — LIFO stack.

Heaps (priority queues, all share a `less` / `compare` interface):

- `MinHeap` — array-based binary [min-heap](<https://en.wikipedia.org/wiki/Heap_(data_structure)>).
- `LeftistHeap` — node-based merge heap (efficient _O(log n)_ merge).
- `SkewHeap` — node-based merge heap (simpler than leftist, same amortized cost).

Trees:

- `SplayTree` — self-adjusting binary search tree; recently accessed elements move to the root.
