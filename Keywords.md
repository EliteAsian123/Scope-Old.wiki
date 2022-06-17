## `extern`

The `extern` keyword allows you to call C functions from the [`extern.c`](../blob/main/src/extern.c) file. The `extern` keyword is **not recommended for use** outside of the standard library.

The syntax for `extern` is `extern(arg0, arg1, arg2, ..., id);`. `id` is the index of the C function in the `externs` array initialized in the [`extern.c`](../blob/main/src/extern.c) file. For example, an id of 0 would reference the `e_print` function. The values are `arg0` to `argN` are pushed onto the stack in the order they are listed.

## `if` and `else`