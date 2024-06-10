# `list-toolkit`

After implementing list-based structures countless times, I finally decided to write them down
as an open source project.

The toolkit deals with lists, related data structures and their practical applications.

## Concepts

A list is a simple yet versatile data structure with a lot of possible design decisions.
I suggest to skim over the wiki in the following order:

* [Backgrounder](./Backgrounder) &mdash; general concepts, their analysis and design decisions. **A must read!**
  * [Improving SLL](./Concepts:-improving-SLL) &mdash; a visual representation of lists operations and analysis of ways to solve the potential problems.
* [Concepts: list API](./Concepts:-list-API) &mdash; a conceptual API for singly and doubly linked lists. **A must read!**
* [Concepts: pointers](./Concepts:-pointers) &mdash; a concept of pointers to list nodes and why they are needed.
* [Concepts: ranges](./Concepts:-ranges) &mdash; a concept of node ranges.
* [Concepts: external list API](./Concepts:-external-list-API) &mdash; external (headless) lists and their uses.
* [Concepts: value list API](./Concepts:-value-list-API) &mdash; value lists.

## DLL: double linked lists

A doubly linked list is the most flexible data structure. The API is described in the following documents:

* [Foundation](./DLL:-foundation) &mdash; the foundational classes and methods of the implementation.
* [Lists](./DLL:-lists) &mdash; the hosted list classes and methods.
* [Pointers](./DLL:-pointers) &mdash; the pointers API for doubly-linked lists.
* [External lists](./DLL:-external-lists) &mdash; the external headless lists API.

## SLL: singly linked lists

A singly linked list is the minimalist data structure yet the most performant.
The API is described in the following documents:

* [Foundation](./SLL:-foundation) &mdash; the foundational classes and methods of the implementation.
* [Lists](./SLL:-lists) &mdash; the hosted list classes and methods.
* [Pointers](./SLL:-pointers) &mdash; the pointers API for singly-linked lists.
* [External lists](./SLL:-external-lists) &mdash; the external headless lists API.

## List utilities

The toolkit provides the following list utilities:

* [List utilities](./Utilities:-lists) &mdash; helpful utilities for working with lists.
* [NT list utilities](./Utilities:-NT-lists) &mdash; utilities for working with `null`-terminated lists.

## Caches

Caches are data structures based on lists. The toolkit provides the following caches:

* [CacheLRU](./Caches#class-cachelru) &mdash; a least recently used (LRU) cache.
* [CacheFIFO](./Caches#class-cachefifo) &mdash; a first in, first out (FIFO) cache.
* [CacheLFU](./Caches#class-cachelfu) &mdash; a least frequently used (LFU) cache.
* [CacheRandom](./Caches#class-cacherandom) &mdash; a cache with randomly removed items.

All caches have the same API but may have different options. The API is described in
this document: [Caches](./Caches).

Additionally it provides a decorator to cache results of a function/method/getter call based on
the first argument: [Cache decorator](./Caches#cachedecoratorjs).

If you want a more complex caching schema for your functions you can easily create more complex decorator.

## Heaps

Heaps are data structures used to track min/max elements efficiently. The toolkit provides
the following heaps:

* [MinHeap](./Heaps:-MinHeap) &mdash; a min-heap. See [Wiki's Heap](https://en.wikipedia.org/wiki/Heap_(data_structure)) for more details.

Strictly speaking heaps are tree-like data structures, which are not usually based on lists.
But they are frequently used together, so we decided to provide them as well.

## Queue

Queue is a classic data structure. See [Wiki's Queue](https://en.wikipedia.org/wiki/Queue_(abstract_data_type)) for more details. The toolkit provides the following queue:

* [Queue](./Queue) &mdash; an adapter for lists.
