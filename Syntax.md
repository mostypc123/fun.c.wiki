## Main function

The main function is called `entry` in fun.c, and instead of argc/argv, a `heap_array` is used:

```c
int entry(heap_array args) {
  cancel args;
  return 0;
}
```

## Variables

In fun.c, variables are very close to variables in the Nim language.

To create a variable, use the `var` or `let` macro:

```c
var editable = (string) "Hello, World"; // var expands to auto
let constant = (string) "Hello, Void!"; // let expands to const auto
```

## Delete

Objects created by fun.c can be deleted by the `delete()` macro:

```c
var hs = heap_string_init("Hello, World!");
delete(hs);
```

## Debug-only lines

The `debug` macro makes a line debug-only. To use debug mode, compile with `-DDEBUG=1`.

## Loops

For infinite while loops, use the `loop` macro.

## Cancel

If you have a function you want to use ignoring the return value, use the `cancel` keyword:

```c
cancel clamp(1, 2, 3);
```