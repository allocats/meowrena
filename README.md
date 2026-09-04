# meowrena.h

A single-header, stb style arena allocator for C.

```c
#define MEOWRENA_IMPL
#include "meowrena.h"
```

Define `MEOWRENA_IMPL` in one source file before including.

## Example

```c
#define MEOWRENA_IMPL
#include "meowrena.h"

static Arena arena = {0};

int main(void) {
    arena_init(&arena, ARENA_MB(1), ALIGN_DEFAULT);

    int* xs = arena_alloc_array(&arena, int, 100);

    for (int i = 0; i < 100; i++) {
        xs[i] = i;
    }

    char* buf = arena_calloc(&arena, 64);
    buf = arena_realloc(&arena, buf, 64, 128);

    arena_reset(&arena);
    arena_destroy(&arena);
}
```

## Alignment

Alignment sets the byte boundary every allocation starts on. `ALIGN_16` means every pointer returned is a multiple of 16 bytes. Use `ALIGN_DEFAULT` unless you have a specific reason (SIMD, hardware buffers, etc).

## API

**`arena_init(arena, default_capacity, byte_alignment)`**
Initializes the arena. No memory is allocated until the *first* `arena_alloc`.

**`arena_alloc(arena, size)`**
Allocates `size` bytes, rounded up to the arena's alignment. Grows to a new block if the current one is full.

**`arena_calloc(arena, size)`**
Same as `arena_alloc`, but zeroes the memory first.

**`arena_realloc(arena, ptr, old_size, new_size)`**
Grows an allocation. If `ptr` is the most recent allocation and there's room left in its block, it grows in place with no copy. Otherwise it allocates a fresh pointer and copies the old data.

**`arena_memcpy(dest, src, size)` / `arena_memset(ptr, value, size)`**
Wrappers around `memcpy`/`memset`.

**`arena_reset(arena)`**
Marks all blocks as empty for reuse. Memory isn't freed or zeroed.

**`arena_destroy(arena)`**
Frees all blocks and resets the arena

**`arena_print_stats(fd, arena, label)`**
Prints block count, usage, and capacity to a file stream.

**`arena_total_usage(arena)` / `arena_total_capacity(arena)`**
Return total bytes used / total bytes allocated.

## Macros

**`ARENA_KB(n)` / `ARENA_MB(n)` / `ARENA_GB(n)`**
Byte size helpers.

**`arena_alloc_array(arena, type, n)`**
Shorthand for `arena_alloc(arena, sizeof(type) * n)`.
