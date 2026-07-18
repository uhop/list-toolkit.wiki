# `list-toolkit`

[![CI][ci-img]][ci-url] [![NPM version][npm-img]][npm-url]

[ci-img]: https://github.com/uhop/list-toolkit/actions/workflows/tests.yml/badge.svg
[ci-url]: https://github.com/uhop/list-toolkit/actions/workflows/tests.yml
[npm-img]: https://img.shields.io/npm/v/list-toolkit.svg
[npm-url]: https://npmjs.org/package/list-toolkit

A toolkit for lists, related data structures, and their practical applications.

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/list-toolkit)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Flist-toolkit&type=wikis).

## Concepts

Lists are simple yet versatile, with many possible design trade-offs.
Suggested reading order:

- [Backgrounder](./Backgrounder) &mdash; general concepts, their analysis and design decisions. **A must read!**
  - [Improving SLL](./Concepts:-improving-SLL) &mdash; a visual representation of lists operations and analysis of ways to solve the potential problems.
- [Choosing a data structure](./Choosing-a-data-structure) &mdash; when to reach for each structure, what it buys, and how it differs from its alternatives.
- [API conventions](./API-conventions) &mdash; toolkit-wide naming rules: getters vs `getXXX()` methods, `size`/`length`, what `push`/`pop` mean per family, and the documented exceptions.
- [Concepts: list API](./Concepts:-list-API) &mdash; a conceptual API for singly and doubly linked lists. **A must read!**
- [Concepts: pointers](./Concepts:-pointers) &mdash; a concept of pointers to list nodes and why they are needed.
- [Concepts: ranges](./Concepts:-ranges) &mdash; a concept of node ranges.
- [Concepts: external list API](./Concepts:-external-list-API) &mdash; external (headless) lists and their uses.
- [Concepts: value list API](./Concepts:-value-list-API) &mdash; value lists.

## DLL: doubly linked lists

The most flexible variant. API reference:

- [Foundation](./DLL:-foundation) &mdash; the foundational classes and methods of the implementation.
- [Lists](./DLL:-lists) &mdash; the hosted list classes and methods.
- [Pointers](./DLL:-pointers) &mdash; the pointers API for doubly-linked lists.
- [External lists](./DLL:-external-lists) &mdash; the external headless lists API.

## SLL: singly linked lists

Minimalist and most performant. API reference:

- [Foundation](./SLL:-foundation) &mdash; the foundational classes and methods of the implementation.
- [Lists](./SLL:-lists) &mdash; the hosted list classes and methods.
- [Pointers](./SLL:-pointers) &mdash; the pointers API for singly-linked lists.
- [External lists](./SLL:-external-lists) &mdash; the external headless lists API.

## Unrolled list

- [UnrolledList](./UnrolledList) &mdash; a chunked value list for bulk pipelines: one allocation per chunk, contiguous iteration, no growth copies. See [Wiki's Unrolled linked list](https://en.wikipedia.org/wiki/Unrolled_linked_list) for more details.

## List utilities

- [List utilities](./Utilities:-lists) &mdash; helpful utilities for working with lists.
- [NT list utilities](./Utilities:-NT-lists) &mdash; utilities for working with `null`-terminated lists.

## Caches

List-based caches with various eviction policies:

- [CacheLRU](./Caches#class-cachelru) &mdash; a least recently used (LRU) cache.
- [CacheFIFO](./Caches#class-cachefifo) &mdash; a first in, first out (FIFO) cache.
- [CacheLFU](./Caches#class-cachelfu) &mdash; a least frequently used (LFU) cache.
- [CacheRandom](./Caches#class-cacherandom) &mdash; a cache with randomly removed items.
- [CacheSLRU](./Caches#class-cacheslru) &mdash; a segmented LRU (scan-resistant) cache.
- [CacheClock](./Caches#class-cacheclock) &mdash; a CLOCK (second chance) cache.

All caches share the same API but may have different options. See [Caches](./Caches).

Also provides a [cache decorator](./Caches#cachedecoratorjs) for function/method results keyed by the first argument.

## Heaps

Efficient min/max tracking:

- [MinHeap](./Heaps:-MinHeap) &mdash; an array-based min-heap. See [Wiki's Heap](<https://en.wikipedia.org/wiki/Heap_(data_structure)>) for more details.
- [IndexedHeap](./Heaps:-IndexedHeap) &mdash; an array-based min-heap with intrusive element indices: O(1) membership, O(log n) update/remove by handle (decrease-key).
- [LeftistHeap](./Heaps:-LeftistHeap) &mdash; a merge-based leftist heap. See [Wiki's Leftist tree](https://en.wikipedia.org/wiki/Leftist_tree) for more details.
- [PairingHeap](./Heaps:-PairingHeap) &mdash; a merge-based pairing heap: O(1) push/merge, decrease-key by node handle. See [Wiki's Pairing heap](https://en.wikipedia.org/wiki/Pairing_heap) for more details.
- [SkewHeap](./Heaps:-SkewHeap) &mdash; a merge-based skew heap. See [Wiki's Skew heap](https://en.wikipedia.org/wiki/Skew_heap) for more details.

## Queue, Stack, and Deque

List-backed adapters:

- [Queue](./Queue) &mdash; a FIFO queue adapter. See [Wiki's Queue](<https://en.wikipedia.org/wiki/Queue_(abstract_data_type)>) for more details.
- [Stack](./Stack) &mdash; a LIFO stack adapter. See [Wiki's Stack](<https://en.wikipedia.org/wiki/Stack_(abstract_data_type)>) for more details.
- [Deque](./Deque) &mdash; a double-ended queue adapter with `rotate()`. See [Wiki's Deque](https://en.wikipedia.org/wiki/Double-ended_queue) for more details.
- [RingBuffer](./RingBuffer) &mdash; an array-backed deque on a circular buffer: contiguous, allocation-free at steady state, optional keep-last-N bounded mode. See [Wiki's Circular buffer](https://en.wikipedia.org/wiki/Circular_buffer) for more details.

## Trees

- [SplayTree](./Trees:-SplayTree) &mdash; a splay tree. See [Wiki's Splay tree](https://en.wikipedia.org/wiki/Splay_tree) for more details.

## Skip list

- [SkipList](./SkipList) &mdash; a probabilistic ordered container with expected _O(log n)_ operations and range scans. See [Wiki's Skip list](https://en.wikipedia.org/wiki/Skip_list) for more details.

## Timer wheel

- [TimerWheel](./TimerWheel) &mdash; a hashed timing wheel: O(1) schedule/cancel/reschedule, logical-time ticks. See [Wiki's Timing wheel](https://en.wikipedia.org/wiki/Timing_wheel) for more details.

## Free list

- [FreeList](./FreeList) &mdash; an intrusive object pool for recycling nodes (GC-pressure control). See [Wiki's Free list](https://en.wikipedia.org/wiki/Free_list) for more details.

## Release history

- [Release notes](./Release-notes) &mdash; per-version release notes (canonical long-form; the README carries a cliff-notes summary).

## Direct links

<details>
<summary>Direct links to files</summary>

- Caches:
  - [cache.js](./Caches#cachejs) &mdash; the main user-facing module.
  - [cache/cache-lru.js](./Caches#cachecache-lrujs) &mdash; the LRU cache.
  - [cache/cache-fifo.js](./Caches#cachecache-fifojs) &mdash; the FIFO cache.
  - [cache/cache-lfu.js](./Caches#cachecache-lfujs) &mdash; the LFU cache.
  - [cache/cache-random.js](./Caches#cachecache-randomjs) &mdash; the random cache.
  - [cache/cache-slru.js](./Caches#cachecache-slrujs) &mdash; the segmented LRU cache.
  - [cache/cache-clock.js](./Caches#cachecache-clockjs) &mdash; the CLOCK cache.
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
  - [heap/indexed-heap.js](./Heaps:-IndexedHeap#heapindexed-heapjs) &mdash; the IndexedHeap implementation.
  - [heap/leftist-heap.js](./Heaps:-LeftistHeap#heapleftist-heapjs) &mdash; the LeftistHeap implementation.
  - [heap/pairing-heap.js](./Heaps:-PairingHeap#heappairing-heapjs) &mdash; the PairingHeap implementation.
  - [heap/skew-heap.js](./Heaps:-SkewHeap#heapskew-heapjs) &mdash; the SkewHeap implementation.
- Queue:
  - [queue.js](./Queue#queuejs) &mdash; the main user-facing module for queues.
- Stack:
  - [stack.js](./Stack#stackjs) &mdash; the main user-facing module for stacks.
- Deque:
  - [deque.js](./Deque#dequejs) &mdash; the main user-facing module for deques.
- Ring buffer:
  - [ring-buffer.js](./RingBuffer#ring-bufferjs) &mdash; the main user-facing module for ring buffers.
- Trees:
  - [tree/splay-tree.js](./Trees:-SplayTree#treesplay-treejs) &mdash; the SplayTree implementation.
- Skip lists:
  - [skip-list.js](./SkipList#skip-listjs) &mdash; the SkipList implementation.
- Timer wheels:
  - [timer-wheel.js](./TimerWheel#timer-wheeljs) &mdash; the TimerWheel implementation.
- Free lists:
  - [free-list.js](./FreeList#free-listjs) &mdash; the FreeList implementation.
- Unrolled lists:
  - [unrolled-list.js](./UnrolledList#unrolled-listjs) &mdash; the UnrolledList implementation.
- Utilities:
  - [list-utils.js](./Utilities:-lists#list-utilsjs) &mdash; list utility functions.
  - [nt-utils.js](./Utilities:-NT-lists#nt-utilsjs) &mdash; null-terminated list utilities.

</details>

<details>
<summary>Direct links to classes</summary>

- Caches:
  - [CacheLRU](./Caches#class-cachelru) &mdash; the LRU cache.
  - [CacheFIFO](./Caches#class-cachefifo) &mdash; the FIFO cache.
  - [CacheLFU](./Caches#class-cachelfu) &mdash; the LFU cache.
  - [CacheRandom](./Caches#class-cacherandom) &mdash; the random cache.
  - [CacheSLRU](./Caches#class-cacheslru) &mdash; the segmented LRU cache.
  - [CacheClock](./Caches#class-cacheclock) &mdash; the CLOCK cache.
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
  - [IndexedHeap](./Heaps:-IndexedHeap#class-indexedheap) &mdash; the indexed min heap class.
  - [LeftistHeap](./Heaps:-LeftistHeap#class-leftistheap) &mdash; the merge-based leftist heap class.
  - [PairingHeap](./Heaps:-PairingHeap#class-pairingheap) &mdash; the merge-based pairing heap class.
  - [SkewHeap](./Heaps:-SkewHeap#class-skewheap) &mdash; the merge-based skew heap class.
- Queues:
  - [Queue](./Queue#class-queue) &mdash; the queue adapter class.
- Stacks:
  - [Stack](./Stack#class-stack) &mdash; the stack adapter class.
- Deques:
  - [Deque](./Deque#class-deque) &mdash; the deque adapter class.
  - [RingBuffer](./RingBuffer#class-ringbuffer) &mdash; the array-backed deque class.
- Trees:
  - [SplayTree](./Trees:-SplayTree#class-splaytree) &mdash; the splay tree class.
  - [SplayTreeNode](./Trees:-SplayTree#class-splaytreenode) &mdash; the splay tree node class.
- Skip lists:
  - [SkipList](./SkipList#class-skiplist) &mdash; the skip list class.
  - [SkipListNode](./SkipList#class-skiplistnode) &mdash; the skip list node class.
- Timer wheels:
  - [TimerWheel](./TimerWheel#class-timerwheel) &mdash; the hashed timing wheel class.
- Free lists:
  - [FreeList](./FreeList#class-freelist) &mdash; the object pool class.
- Unrolled lists:
  - [UnrolledList](./UnrolledList#class-unrolledlist) &mdash; the chunked value list class.

</details>
