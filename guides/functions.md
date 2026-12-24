# Functions

Functions in LLVM IR are defined using the `define` keyword. Every function has a return type, a name associated with it and a list of parameters with their respective data types.

## Function Definitions

A function definition contains the actual implementation of a function.

```llvm
define i32 @add(i32 %a, i32 %b) {
    %result = add i32 %a, %b
    ret i32 %result
}
```

- `define` – defines a function.
- `i32` – specifies the return type.
- `@add` – specifies the function name.
- `i32 %a, i32 %b` – specifies the parameters.
- `ret` – returns a value with its specified type. (This also terminates the function)

Function names are prefixed with `@`.

## Basic Blocks

Every function definition consists basic blocks. These blocks separate different parts of the implementation of a function and are defined with a label.
While not enforced, it is recommended to start the function implementation with a block called `entry`.
In order to navigate to other block you can use the br instruction. (`br label %next_label`)

Each block must end with either a `ret` instruction or a `ret` instruction.

```llvm
define i32 @food() {
entry:
    br label %exit

exit:
    ret i32 0
}
```

## Function Calls

Functions are called using the `call` instruction.

```llvm
define i32 @foo() {
entry:
    %result = call i32 @add(i32 10, i32 20)
    ret i32 0
}
```

The return value is assigned to `%result`.

## Void Functions

Functions that do not return a value should use the special `void` return type. This type does not contain a value and can therefore not be assigned to a value.

```llvm
define void @foo() {
entry:
    ret void
}
```

## Variadic Functions

LLVM IR supports functions that accept a variable number of arguments. These are denoted using `...`.

```llvm
declare i32 @printf(ptr, ...)
```

In order to access variadic arguments, LLVM IR provides the `va_arg` instruction as well as dedicated intrinsic functions.

- `llvm.va_start` – initializes the argument list.
- `va_arg` – retrieves the next argument with the specified data type and advances the argument list.
- `llvm.va_end` – terminates argument processing.
- `llvm.va_copy` – creates a copy of the argument list.

```llvm
; Argument list layout on Unix x86-64
%va_list = type { i32, i32, ptr, ptr }

declare void @llvm.va_start.p0(ptr)
declare void @llvm.va_end.p0(ptr)

define i32 @sum(i32 %a, ...) {
entry:
    %args = alloca %va_list
    call void @llvm.va_start.p0(ptr %args)

    %b = va_arg ptr %args, i32
    %c = va_arg ptr %args, i32

    call void @llvm.va_end.p0(ptr %args)

    %tmp = add i32 %a, %b
    %result = add i32 %tmp, %c

    br label exit

exit:
    ret i32 %result
}

define i32 @main() {
entry:
    %result = call i32 (i32, ...) @sum(i32 10, i32 20, i32 30)
    ret i32 %result
}
```

The function returns the sum of the given values, in this case`60`.

It is important to clarify that LLVM IR does not automatically provide information about the number or data types of variadic arguments. 
Therefore information about this must be known by the function or provided through other parameters.

The underlying structure of `va_list` and support for `va_arg` depend on the target architecture (x86-64, ARM, MISP) and the ABI (Windows, Linux, MacOS).

## Function Types

A function type consists of its return type and parameter types.

| Function type | Description |
|---|---|
| `i32 (i32, i32)` | Takes two integers and returns an integer |
| `void ()` | Takes no parameters and returns nothing |
| `i1 (i64)` | Takes a 64-bit integer and returns a boolean |
| `i32 (ptr, ...)` | Takes a pointer and a variable number of arguments |

## Function Pointers

Functions can be referenced through pointers and called indirectly.

```llvm
define i32 @execute(ptr %func) {
entry:
    %result = call i32 %func(i32 10, i32 20)
    ret i32 %result
}
```

---

**Next:** [Command-Line-Arguments](./command-line-arguments.md) | [Arithmetic Operations](./arithmetic.md)
