A classic `null`-terminated singly linked list looks something like that:

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  head --> a --> b --> c --> d --> null
```

It takes _O(n)_ time to traverse the list and calculate the length of the list.
Saving the list's length in a variable solves this problem, but introduces a new one:
a linear time traversal when we remove a section of a list or add it to a list.
More on that later.

# Operations on the front of the list

An efficient adding of a node to the list is possible at the `head` only:

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  x(("`**x**`"))
  head --> x --> a --> b --> c --> d --> null
```

This is _O(1)_ time.

Removing a node from the front is _O(1)_ time too:

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  x(("`**x**`"))
  head --> a --> b --> c --> d --> null
  removed --> x
```

# Operations on the back of the list

Adding to the end of the list will take _O(n)_ time to find the last node and _O(1)_ time
to add the new node:

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  x(("`**x**`"))
  head --> a --> b --> c --> d --> x --> null
```

It can be solved with a single pointer to the last node:

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  head --> a --> b --> c --> d --> null
  last --> d
```

Now adding a new node to the back will take _O(1)_ time &mdash; the same as to the front:

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  x(("`**x**`"))
  head --> a --> b --> c --> d --> x --> null
  last --> x
```

Unfortunately it doesn't help to pop a node from the back &mdash; we still need to traverse the whole list
for that.

# Operations on the middle of the list

For example, we have a pointer to a node in the middle of the list:

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  head --> a --> b --> c --> d --> null
  p --> b
```

We can add a new node in the middle of the list **after** the pointer `p`:

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  x(("`**x**`"))
  head --> a --> b --> x --> c --> d --> null
  p --> b
```

While doing that we can efficiently maintain the `last` pointer:

- if `p === last`, the new node becomes the last
- otherwise `last` is unchanged

Or we can remove the next node after the pointer `p`:

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  head --> a --> b --> d --> null
  p --> b
  removed --> c
```

While doing that we can efficiently maintain the `last` pointer:

- if `p.next === last`, `last` becomes `p`
- otherwise `last` is unchanged

Given all that we can manipulate a node if we know its previous node. With that we can remove the node,
add a new node before it, and add a new node after it.

One of the problems with this approach is that there is no previous node for the front node.
It can be solved with circular lists.

## Extracting a range of nodes

This is a generalization of removing a node in the middle of the list. The range is defined
by a previous node of the first node of the range (`prevFrom`) and the last node of the range (`to`):

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  head --> a --> b --> c --> d --> null
  prevNode --> a
  to --> c
```

Extracting them will take _O(1)_ time:

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  head --> a --> d --> null
  last --> d
  extractedHead --> b --> c --> null
  extractedTail --> c
```

This operation can maintain the `last` pointer in the constant time.

# Circular lists

The last node's next pointer points to the first node:

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  head --> a --> b --> c --> d --> a
```

With `last` it looks like this:

```mermaid
flowchart LR
  a((a))
  b((b))
  c((c))
  d((d))
  head --> a --> b --> c --> d --> a
  last --> d
```

This way `last` is the previous node for the front node. We have all possible operations described above
for all nodes.

# Hosted vs. headless lists

All examples above show headless lists: all nodes are functionally equal, a list is represented
as an external object with two pointers (`head` and `last`).

Headless lists cannot be empty. Having no nodes should be handled as a special case.

Introducing a head node simplifies things considerably. The head node serves as a host for other nodes.

The empty list:

```mermaid
flowchart LR
  list((list))
  list --> list
```

Added a new node:

```mermaid
flowchart LR
  list((list))
  x(("`**x**`"))
  list --> x --> list
```

It can be seen that the head node is always the first and the last node in the list.
Logically, it serves as the previous node for the first and the next node for the last node.
It can be used to keep some bookkeeping information about the list, like the `last` pointer.

# General operations on circular singly linked lists

## `pop()`

Having the previous node allows us to define the necessary operations:

```js
const pop = prev => {
  const node = prev.next,
    next = node.next;

  // exclude the node
  prev.next = next;

  // circle the node
  node.next = node;

  return {extracted: {prevFrom: node, to: node}, rest: next === node ? null : next};
};
```

This function extracts the node and returns the rest of the list. It takes _O(1)_ time.

## `extract()`

This operation is generalization of `pop()` above. It takes _O(1)_ time:

```js
const extract = ({prevFrom, to = prevFrom.next}) => {
  const node = prevFrom.next,
    next = to.next;

  // exclude the range
  prevFrom.next = to.next;

  // circle the range
  to.next = node;

  return {extracted: {prevFrom: to, to}, rest: next === node ? null : next};
};
```

We can see that `pop(prev) === extract({prevFrom: prev})`.

## `splice()`

```js
export const splice = (target, {prevFrom, to = prevFrom.next}) => {
  // form the combined head
  const next = target.next;
  target.next = prevFrom.next;

  // finish the combined  tail
  prevFrom.next = to.next;
  to.next = next;

  return target;
};
```

This function removes a range of nodes from its list and adds it after the target node.
The range is defined by a previous node of the first node and the last node (inclusive).
It takes _O(1)_ time.

## Traversal

Headless circular lists:

```js
let node = head;
do {
  // do something with the node
  node = node.next;
} while (node !== head);
```

Hosted circular lists:

```js
for (let node = list.next; node !== list; node = node.next) {
  // do something with the node
}
```

An inclusive range (from `fromNode` to `toNode`):

```js
for (let node = fromNode; ; node = node.next) {
  // do something with the node
  if (node === toNode) break;
}
```

## Complexity considerations

Note that if our list maintains a number of elements, `splice()` immediately becomes _O(k)_
because we have to go and count all nodes in the range in order to update the list's count.
Obviously, we don't want to do it in the off-chance that the list's size is required.

In fact, we rarely need to know the size, especially when we can trivially check the list
for emptiness in _O(1)_ time.

The same goes for another "popular feature" of some list implementations: keeping a reference
to the list in the node. While it can be useful, it requires updating the list reference for
every node while splicing, which makes it immediately become _O(k)_.
