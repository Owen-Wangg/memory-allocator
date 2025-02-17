# Memory Allocator

A `malloc` / `free` / `realloc` heap allocator in C, built in five stages: from a pointer-arithmetic
warm-up up to an allocator with boundary tags, coalescing in both directions, and in-place `realloc`.
It manages a heap inside a caller-provided memory region and supports several independent heaps
at the same time, without any global state.

## Contents

- [Features](#features)
- [Design](#design)
- [API](#api)
- [Project Stages](#project-stages)
- [Building and Testing](#building-and-testing)
- [Constraints](#constraints)
- [Known Limitations](#known-limitations)

## Features

- **Implicit free list** with first-fit placement
- **Block splitting**, so large free blocks are not wasted on small requests
- **Boundary tags** (header and footer) for O(1) access to the previous block
- **Coalescing in both directions** on `free`
- **In-place `realloc`** that shrinks or grows into neighbouring free blocks before falling back to allocate, copy, and free
- **8-byte alignment** for every returned pointer
- **No globals:** all state is stored in the heap region, so several heaps can be used at once

## Design

### Heap layout

```
heap_start ──► ┌───────────────────────┐
               │ heap size (size_t)    │  ◄── heap handle
               ├───────────────────────┤
               │ header  │ size | a    │ ┐
               │ payload (8B aligned)  │ │ block 0
               │ footer  │ size | a    │ ┘
               ├───────────────────────┤
               │ header  │ size | a    │ ┐
               │ payload               │ │ block 1
               │ footer  │ size | a    │ ┘
               ├───────────────────────┤
               │          ...          │
heap_end   ──► └───────────────────────┘
```

### Block format

Each block starts with an 8-byte **header** and ends with an 8-byte **footer**. Both hold the same
word:

| Bits | Meaning |
| --- | --- |
| `63:1` | Total block size in bytes (header + payload + footer); always a multiple of 8 |
| `0` | Allocated flag (`1` = allocated, `0` = free) |

Block sizes are always multiples of 8, so the low bit is free to use as the allocated flag. The
footer lets `free` read the size and status of the previous block in constant time, which is what
makes coalescing in both directions cheap. The helper functions that read and write these fields
are in [`task5/cpen212common.h`](task5/cpen212common.h).

### Allocation

`cpen212_alloc` rounds the request up to 8 bytes, adds 16 bytes for the header and footer, and
walks the heap block by block until it finds a free block that fits. If the leftover space can hold
another block, it splits the block and returns the remainder to the heap. Requests so large that
the padded size would overflow `size_t` return `NULL`.

### Freeing

`cpen212_free` clears the allocated bit, then:

1. reads the previous block's footer and, if that block is free, merges into it, and
2. checks the next block's header and, if that block is free, absorbs it.

### Reallocation

`cpen212_realloc` tries, in order:

1. **Shrink in place**: if the new size fits, split off the tail as a free block.
2. **Grow forward**: merge with the next block if it is free and the combined size is enough.
3. **Grow backward**: merge with the previous block if it is free and the combined size is enough,
   moving the existing data down with `memmove`, since the old and new regions can overlap.
4. **Fallback**: allocate a new block, `memcpy` the smaller of the old and new sizes, and free the old block.

## API

Declared in [`cpen212alloc.h`](task5/cpen212alloc.h):

```c
void *cpen212_init(void *heap_start, void *heap_end);       // returns a heap handle
void *cpen212_alloc(void *heap_handle, size_t nbytes);       // NULL if no block fits
void  cpen212_free(void *heap_handle, void *p);
void *cpen212_realloc(void *heap_handle, void *prev, size_t nbytes);
```

Example:

```c
static uint8_t region[4096];
void *h = cpen212_init(region, region + sizeof(region));

int *a = cpen212_alloc(h, 10 * sizeof(int));
a = cpen212_realloc(h, a, 20 * sizeof(int));
cpen212_free(h, a);
```

## Project Stages

Each `taskN/` folder is a self-contained snapshot that builds on the previous one:

| Folder | What it adds |
| --- | --- |
| [`task1/`](task1) | **crazylist**: a linked list whose cell pointer points to the *middle* of the struct, as practice for the header arithmetic used later. Implements `first`, `rest`, `find`, `insert_sorted`, `reverse`, `print_list`, and an `enclosing_struct` that does not use `offsetof`. |
| [`task2/`](task2) | Basic allocator: headers, first-fit, splitting, and a naive `realloc` (allocate, copy, free). No coalescing. |
| [`task3/`](task3) | Coalescing with the **next** free block on `free`. |
| [`task4/`](task4) | Footers (boundary tags) and coalescing in **both** directions. |
| [`task5/`](task5) | **In-place `realloc`** that can shrink and grow into neighbouring free space. |

## Building and Testing

Each task folder has a `Makefile` that links the allocator against a trace-driven test harness
(`lib212alloc.a`) supplied by the course:

```bash
cd task5
make
./cpen212alloc path/to/trace.lua
```

The traces are Lua scripts that call `init`, `alloc`, `free`, `realloc`, and `debug` on the
allocator. For example:

```lua
h = init(1024)
p = assert(alloc(h, 100))
p = assert(realloc(h, p, 200))
free(h, p)
```

Task 1 includes its own test program:

```bash
cd task1
cc -o test_crazylist test_crazylist.c crazylist.c
./test_crazylist
```

> The harness library and traces were hosted on the course server and are not in this repository.
> To test without them, write a small `main` that calls the API directly and link it with
> `cpen212alloc.c`.

## Constraints

The allocator was written under these rules:

- no global or `static` variables, and no system calls or libc allocation in the allocator
- per-heap overhead of at most 64 bytes, and a minimum block size of at most 32 bytes
- 8-byte granularity and alignment
- several independent heaps usable at the same time
- every operation finishes in under 5 ms

## Known Limitations

- First-fit search over an implicit list takes O(n) time in the number of blocks. An explicit or
  segregated free list would make allocation faster.
- Shrinking in place splits off the tail as a free block but does not merge it with a free block
  that follows, so two adjacent free blocks can exist until the next `free` next to them.
- The grow paths in `realloc` try the next block and the previous block separately, but never both
  together.
