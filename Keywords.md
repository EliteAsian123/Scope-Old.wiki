## `extern`

The `extern` keyword allows you to call C functions from the [`extern.c`](../blob/main/src/extern.c) file. The `extern` keyword is **not recommended for use** outside of the standard library.

The syntax for `extern` is `extern(arg0, arg1, arg2, ..., id);`. `id` is the index of the C function in the `externs` array initialized in the [`extern.c`](../blob/main/src/extern.c) file. For example, an id of 0 would reference the `e_print` function. The values `arg0` to `argN` are pushed onto the stack in the order they are listed.

## `with`

The `with` keyword allows you to initialize an array (of any size) where all of the elements are set to a specific expression. The following example will create an integer array and fill all `1024` elements with the value of `-10`.

```dart
int[] array = new int[1024] with -10;
```

Note that each element in the array is a **copied version** of the result of the expression.

The only valid syntax for a `with` expression is `new TYPE[LEN] with EXPR`. The result of `EXPR` must match `TYPE`.