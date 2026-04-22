# Current ABI specification

## Struct Layout
However LLVM lays out structs by default. It's most likely consistent with the C ABI on the target platform.

## Function Calling
 - `self` is passed as the first argument in case of member functions
 - Return values are passed as the last argument.
 - Void return value is still passed as `void*` as a last argument.
 - All arguments are passed indirectly, via pointers.
 - Name mangling is nonexistent, we just prepend `hylo_` to the function name. See WIP PR for real name mangling: https://github.com/hylo-lang/hylo-new/pull/94

Examples:

```hylo
fun f(param1: let Int, param2: inout Int32) -> Int64

// translates to:
// void hylo_f(intptr_t const* param1, int32_t* param2, intptr_t* returnValue);
```

```hylo
struct P {
  var x: Int32
  var y: Int32

  fun negated() -> P 
}

// translates to:
// void hylo_negated(P const* self, P* returnValue);
```

## Tips:
For interop, you can use `@extern` to declare functions that are implemented in C. Hylo can use their declarations, while you can implement their body in C.

```hylo
@extern("hylo_print_int")
fun print(x: Int) -> Void
```

```c
void hylo_print_int(intptr_t* x, void* returnValue) {
  printf("%ld\n", *x);
}
```

You can emit an object file from a hylo module using the `--emit=object` flag of hc.