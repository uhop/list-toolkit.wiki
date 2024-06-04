# `list-toolkit`

After implementing list-based structures countless times, I finally decided to write them down
as an open source project.

The toolkit deals with lists, related data structures and their practical applications.

## Concepts

A list is a simple yet versatile data structure with a lot of possible design decisions.
I suggest to skim over the wiki in the following order:

* [Backgrounder](./Backgrounder) &mdash; general concepts, their analysis and design decisions. **A must read!**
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

## Caches

## Heaps
