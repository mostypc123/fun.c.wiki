If you want to make heap arrays easily, the `heap_array` type is great.

## Usage

First, we need to initialize it:

```c
var arr = heap_array_init();
```

We can add items:

```c
heap_array_push(arr, "Hello, Array!");
```

After you finish using it, you can use the `delete()` macro, or you can manually run `__func_free_heap_arr()`.

## Signature

```c
typedef struct __heap_array {
  void* data;
  size_t current_size;
  size_t length;
} __heap_array;
```

(a typedef is used so you dont have to write the `*`)