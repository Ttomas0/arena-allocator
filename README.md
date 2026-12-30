# arena-allocator

Arena allocator in C on top of virtual memory: reserve a large address range, commit pages as they are needed, free everything at once.

![C99](https://img.shields.io/badge/C-99-blue) ![status](https://img.shields.io/badge/status-learning%20project-green) ![license](https://img.shields.io/badge/license-MIT-purple)

> Full write-up: [Building an arena allocator with virtual memory in C](https://ensotomasgarcia.com/blog/arena-allocator-c/) ([en español](https://ensotomasgarcia.com/blog/arena-allocator-c-es/))

---

## Overview

`arena_create` reserves a range of virtual addresses and commits only the first part.
`arena_push` moves a position forward and commits more memory when the position passes
what is already committed. There is no per-block header and no per-block free: you pop
back to a position, clear the arena, or destroy it.

---

## Build & run

```bash
gcc -Wall -Wextra arena.c -o arena_test
./arena_test
```

The demo reserves 1 GiB and pushes 16 MiB each time you press Enter. Watch it in `htop`:
`VIRT` stays fixed while `RES` grows. Stop it with Ctrl+C.

---

## API reference

| function / macro | description |
|---|---|
| `arena_create(reserve_size, commit_size)` | reserves the address range and commits the first `commit_size` bytes; both are rounded up to the page size |
| `arena_push(arena, size, non_zero)` | returns `size` bytes, or `NULL` if the reserve is full; memory is zeroed unless `non_zero` is true |
| `arena_pop(arena, size)` | moves the position back by `size` bytes |
| `arena_pop_to(arena, position)` | moves the position back to `position` |
| `arena_clear(arena)` | empties the arena and keeps the memory committed |
| `arena_destroy(arena)` | releases the whole range |
| `PUSH_STRUCT(arena, T)` / `PUSH_ARRAY(arena, T, n)` | typed helpers; the `_NZ` versions skip zeroing |

---

## Based on

- [Untangling lifetimes: the arena allocator — Ryan Fleury](https://www.rfleury.com/p/untangling-lifetimes-the-arena-allocator)

---

## Related

- [memory-allocator-c](https://github.com/Ttomas0/memory-allocator-c) — a general-purpose `malloc`/`free` with a free list, for allocations with unpredictable lifetimes.
