## `#insert`

> **Warning**
> 
> It is recommended to use `import` instead of this `#insert`.

<br/>

The `#insert` directive is replaced with the specified file's contents as if it was part of that file to begin with. This directive inserts files relative to the *Scope* executable. `#insert` does not guarantee import-loop safety, nor does it guarantee that each file will be inserted once. Each file could be inserted multiple times causing errors.

The syntax for `#insert` is `#insert FILE_PATH`. `FILE_PATH` is a non-string argument that does not support globbing (`Standard/*`, etc.) and must include the `.scope` file extension. The following is an example which inserts the `Standard/Core` file.

```
#insert Standard/Core.scope
```

## `extern`

> **Warning**
> 
> The `extern` keyword is not recommended for use outside of the standard library.

<br/>

The `extern` keyword allows you to call C functions from the [`extern.c`](../blob/main/src/extern.c) file.

The syntax for `extern` is `extern(arg0, arg1, arg2, ..., id);`. `id` is the index of the C function in the `externs` array initialized in the [`extern.c`](../blob/main/src/extern.c) file. For example, an id of 0 would reference the `e_print` function. The values `arg0` to `argN` are pushed onto the stack in the order they are listed.

## `import`

The `import` keyword, similar to the `#insert` directive, allows you to import another file's declarations and variables. Unlike `#insert`, `import` makes sure that each file is only imported **once**. Import-loops are not possible with `import`. This keyword imports files relative to the Scope executable.

The syntax for `import` is `import "FILE_NAME";`. FILE_NAME is a string argument that supports globbing (`Standard/*`, etc.) and doesn't include the `.scope` file extension. The following is an example which inserts the `Standard/Core` file.

```java
import "Standard/Core";
```

## `with`

The `with` keyword allows you to initialize an array (of any size) where all of the elements are set to a specific expression. The following example will create an integer array and fill all `1024` elements with the value of `-10`.

```dart
int[] array = new int[1024] with -10;
```

Note that each element in the array is a **copied version** of the result of the expression.

The only valid syntax for a `with` expression is `new TYPE[LEN] with EXPR`. The result of `EXPR` must match `TYPE`.