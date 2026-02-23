# `list-toolkit`

After implementing list-based structures countless times, I finally decided to write them down
as an open source project.

The toolkit deals with lists, related data structures and their practical applications.

## Concepts

A list is a simple yet versatile data structure with a lot of possible design decisions.
I suggest to skim over the wiki in the following order:

- [Backgrounder](./Backgrounder) &mdash; general concepts, their analysis and design decisions. **A must read!**
  - [Improving SLL](./Concepts:-improving-SLL) &mdash; a visual representation of lists operations and analysis of ways to solve the potential problems.
- [Concepts: list API](./Concepts:-list-API) &mdash; a conceptual API for singly and doubly linked lists. **A must read!**
- [Concepts: pointers](./Concepts:-pointers) &mdash; a concept of pointers to list nodes and why they are needed.
- [Concepts: ranges](./Concepts:-ranges) &mdash; a concept of node ranges.
- [Concepts: external list API](./Concepts:-external-list-API) &mdash; external (headless) lists and their uses.
- [Concepts: value list API](./Concepts:-value-list-API) &mdash; value lists.

## DLL: doubly linked lists

A doubly linked list is the most flexible data structure. The API is described in the following documents:

- [Foundation](./DLL:-foundation) &mdash; the foundational classes and methods of the implementation.
- [Lists](./DLL:-lists) &mdash; the hosted list classes and methods.
- [Pointers](./DLL:-pointers) &mdash; the pointers API for doubly-linked lists.
- [External lists](./DLL:-external-lists) &mdash; the external headless lists API.

## SLL: singly linked lists

A singly linked list is the minimalist data structure yet the most performant.
The API is described in the following documents:

- [Foundation](./SLL:-foundation) &mdash; the foundational classes and methods of the implementation.
- [Lists](./SLL:-lists) &mdash; the hosted list classes and methods.
- [Pointers](./SLL:-pointers) &mdash; the pointers API for singly-linked lists.
- [External lists](./SLL:-external-lists) &mdash; the external headless lists API.

## List utilities

The toolkit provides the following list utilities:

- [List utilities](./Utilities:-lists) &mdash; helpful utilities for working with lists.
- [NT list utilities](./Utilities:-NT-lists) &mdash; utilities for working with `null`-terminated lists.

## Caches

Caches are data structures based on lists. The toolkit provides the following caches:

- [CacheLRU](./Caches#class-cachelru) &mdash; a least recently used (LRU) cache.
- [CacheFIFO](./Caches#class-cachefifo) &mdash; a first in, first out (FIFO) cache.
- [CacheLFU](./Caches#class-cachelfu) &mdash; a least frequently used (LFU) cache.
- [CacheRandom](./Caches#class-cacherandom) &mdash; a cache with randomly removed items.

All caches have the same API but may have different options. The API is described in
this document: [Caches](./Caches).

Additionally it provides a decorator to cache results of a function/method call based on
the first argument: [Cache decorator](./Caches#cachedecoratorjs).

If you want a more complex caching schema for your functions, you can easily create a more complex decorator.

## Heaps

Heaps are data structures used to track min/max elements efficiently. The toolkit provides
the following heaps:

- [MinHeap](./Heaps:-MinHeap) &mdash; an array-based min-heap. See [Wiki's Heap](<https://en.wikipedia.org/wiki/Heap_(data_structure)>) for more details.
- [LeftistHeap](./Heaps:-LeftistHeap) &mdash; a merge-based leftist heap. See [Wiki's Leftist tree](https://en.wikipedia.org/wiki/Leftist_tree) for more details.
- [SkewHeap](./Heaps:-SkewHeap) &mdash; a merge-based skew heap. See [Wiki's Skew heap](https://en.wikipedia.org/wiki/Skew_heap) for more details.

Strictly speaking, heaps are tree-like data structures, which are not usually based on lists.
But they are frequently used together, so we decided to provide them as well.

## Queue and Stack

Queue and Stack are classic data structures. The toolkit provides adapters for lists:

- [Queue](./Queue) &mdash; a FIFO queue adapter. See [Wiki's Queue](<https://en.wikipedia.org/wiki/Queue_(abstract_data_type)>) for more details.
- [Stack](./Stack) &mdash; a LIFO stack adapter. See [Wiki's Stack](<https://en.wikipedia.org/wiki/Stack_(abstract_data_type)>) for more details.

## Trees

The toolkit provides the following tree implementations:

- [SplayTree](./Trees:-SplayTree) &mdash; a splay tree. See [Wiki's Splay tree](https://en.wikipedia.org/wiki/Splay_tree) for more details.

## Direct links

<details>
<summary>Direct links to files</summary>

- Caches:
  - [cache.js](./Caches#cachejs) &mdash; the main user-facing module.
  - [cache/cache-lru.js](./Caches#cachecache-lrujs) &mdash; the LRU cache.
  - [cache/cache-fifo.js](./Caches#cachecache-fifojs) &mdash; the FIFO cache.
  - [cache/cache-lfu.js](./Caches#cachecache-lfujs) &mdash; the LFU cache.
  - [cache/cache-random.js](./Caches#cachecache-randomjs) &mdash; the random cache.
  - [cache/decorator.js](./Caches#cachedecoratorjs) &mdash; the cache decorator.
- DLL:
  - [list/nodes.js](./DLL:-foundation#listnodesjs) &mdash; the foundational module that provides base classes.
  - Hosted node-based DLL:
    - [list.js](./DLL:-lists#listjs) &mdash; the main user-facing module for doubly linked lists.
    - [list/core.js](./DLL:-lists#listcorejs) &mdash; the implementation.
  - Hosted value-based DLL:
    - [value-list.js](./DLL:-lists#value-listjs) &mdash; the main user-facing module.
    - [list/value.js](./DLL:-lists#listvaluejs) &mdash; the implementation.
  - External headless node-based DLL:
    - [ext-list.js](./DLL:-external-lists#ext-listjs) &mdash; the main user-facing module.
    - [list/ext.js](./DLL:-external-lists#listextjs) &mdash; the implementation.
  - External headless value-based DLL:
    - [ext-value-list.js](./DLL:-external-lists#ext-value-listjs) &mdash; the main user-facing module.
    - [list/ext-value.js](./DLL:-external-lists#listext-valuejs) &mdash; the implementation.
  - [list/ptr.js](./DLL:-pointers#listptrjs) &mdash; the pointer module used by hosted DLL.
- SLL:
  - [slist/nodes.js](./SLL:-foundation#slistnodesjs) &mdash; the foundational module that provides base classes.
  - Hosted node-based SLL:
    - [slist.js](./SLL:-lists#slistjs) &mdash; the main user-facing module for singly linked lists.
    - [slist/core.js](./SLL:-lists#slistcorejs) &mdash; the implementation.
  - Hosted value-based SLL:
    - [value-slist.js](./SLL:-lists#valueslistjs) &mdash; the main user-facing module.
    - [slist/value.js](./SLL:-lists#slistvaluejs) &mdash; the implementation.
  - External headless node-based SLL:
    - [ext-slist.js](./SLL:-external-lists#ext-slistjs) &mdash; the main user-facing module.
    - [slist/ext.js](./SLL:-external-lists#slistextjs) &mdash; the implementation.
  - External headless value-based SLL:
    - [ext-value-slist.js](./SLL:-external-lists#ext-valueslistjs) &mdash; the main user-facing module.
    - [slist/ext-value.js](./SLL:-external-lists#slistext-valuejs) &mdash; the implementation.
  - [slist/ptr.js](./SLL:-pointers#slistptrjs) &mdash; the pointer module used by hosted SLL.
- Heaps:
  - [heap.js](./Heaps:-MinHeap#heapjs) &mdash; the main user-facing module for heaps.
  - [heap/min-heap.js](./Heaps:-MinHeap#heapmin-heapjs) &mdash; the MinHeap implementation.
  - [heap/leftist-heap.js](./Heaps:-LeftistHeap#heapleftist-heapjs) &mdash; the LeftistHeap implementation.
  - [heap/skew-heap.js](./Heaps:-SkewHeap#heapskew-heapjs) &mdash; the SkewHeap implementation.
- Queue:
  - [queue.js](./Queue#queuejs) &mdash; the main user-facing module for queues.
- Stack:
  - [stack.js](./Stack#stackjs) &mdash; the main user-facing module for stacks.
- Trees:
  - [tree/splay-tree.js](./Trees:-SplayTree#treesplay-treejs) &mdash; the SplayTree implementation.

</details>

<details>
<summary>Direct links to classes</summary>

- Caches:
  - [CacheLRU](./Caches#class-cachelru) &mdash; the LRU cache.
  - [CacheFIFO](./Caches#class-cachefifo) &mdash; the FIFO cache.
  - [CacheLFU](./Caches#class-cachelfu) &mdash; the LFU cache.
  - [CacheRandom](./Caches#class-cacherandom) &mdash; the random cache.
- DLL:
  - [Node](./DLL:-foundation#class-node) &mdash; the foundational node class.
  - [HeadNode](./DLL:-foundation#class-headnode) &mdash; the class used by hosted DLL as the head node.
  - [ValueNode](./DLL:-foundation#class-valuenode) &mdash; the class used by value-based DLL as the value node.
  - [PtrBase](./DLL:-foundation#class-ptrbase) &mdash; the base class for DLL pointers.
  - [ExtListBase](./DLL:-foundation#class-extlistbase) &mdash; the base class for DLL external lists.
  - [List](./DLL:-lists#class-list) &mdash; the list class that implements node-based DLL.
  - [ValueList](./DLL:-lists#class-valuelist) &mdash; the list class that implements value-based DLL.
  - [ExtList](./DLL:-external-lists#class-extlist) &mdash; the list class that implements an external headless node-based DLL.
  - [ExtValueList](./DLL:-external-lists#class-extvaluelist) &mdash; the list class that implements an external headless value-based DLL.
  - [Ptr](./DLL:-pointers#class-ptr) &mdash; the pointer class used by hosted DLL.
- SLL:
  - [Node](./SLL:-foundation#class-node) &mdash; the foundational node class.
  - [HeadNode](./SLL:-foundation#class-headnode) &mdash; the class used by hosted SLL as the head node.
  - [ValueNode](./SLL:-foundation#class-valuenode) &mdash; the class used by value-based SLL as the value node.
  - [PtrBase](./SLL:-foundation#class-ptrbase) &mdash; the base class for SLL pointers.
  - [ExtListBase](./SLL:-foundation#class-extlistbase) &mdash; the base class for SLL external lists.
  - [SList](./SLL:-lists#class-slist) &mdash; the list class that implements node-based SLL.
  - [ValueSList](./SLL:-lists#class-valueslist) &mdash; the list class that implements value-based SLL.
  - [ExtSList](./SLL:-external-lists#class-extslist) &mdash; the list class that implements an external headless node-based SLL.
  - [ExtValueSList](./SLL:-external-lists#class-extvalueslist) &mdash; the list class that implements an external headless value-based SLL.
  - [Ptr](./SLL:-pointers#class-ptr) &mdash; the pointer class used by hosted SLL.
- Heaps:
  - [MinHeap](./Heaps:-MinHeap#class-minheap) &mdash; the array-based min heap class.
  - [LeftistHeap](./Heaps:-LeftistHeap#class-leftistheap) &mdash; the merge-based leftist heap class.
  - [SkewHeap](./Heaps:-SkewHeap#class-skewheap) &mdash; the merge-based skew heap class.
- Queues:
  - [Queue](./Queue#class-queue) &mdash; the queue adapter class.
- Stacks:
  - [Stack](./Stack#class-stack) &mdash; the stack adapter class.
- Trees:
  - [SplayTree](./Trees:-SplayTree#class-splaytree) &mdash; the splay tree class.
  - [SplayTreeNode](./Trees:-SplayTree#class-splaytreenode) &mdash; the splay tree node class.

</details>
