# Data Types

In order to store data LLVM IR divides data into low-level data types. In comparison to languages such as Rust or TypeScript LLVM IR does not have dedicated types for strings, classes or other complex data structures like linked lists.

## Integers

Contrary to implementations in other languages LLVM IR contains arbitrarily sized integers. These are denoted with an `i` followed by their size in bits. 
The benefit hereby lies in being able to explicitly choose how many bits one wants to allocate towards a value. It is important to note that LLVM IR does not distinguish between signed and unsigned integers.

```llvm
define i32 @main() {
entry:
    %a = alloca i8 ; 8 bit integer
    %b = alloca i13; 13 bit integer

    store i8 42, ptr %a
    store i13 1234, ptr %b

    ret i32 0 ; the return value is a 32 bit integer
}
```

## Booleans

LLVM IR does not have an explicit type for booleans, therefore an integer with 1 bit is used for booleans. 
A value of `1` stands for `true`, `0` means `false`. 
In order to help with differentiating semantic booleans from other i1 values LLVM IR provides global constants `true` and `false` which have the values `1` and `0` respectively.

```llvm
define i32 @main() {
entry:
    %flag = alloca i1 ; boolean flag

    ; true
    store i1 true, ptr %flag    
    store i1 1, ptr %flag    

    ; false
    store i1 false, ptr %flag
    store i1 0, ptr %flag

    ret i32 0
}

```

## Floating-Point Numbers

Unlike integers, LLVM IR does not support arbitrarily sized floating-point numbers. Instead, it provides a predefined set of floating-point types with different bit widths, precision and numerical ranges.

| Type | Size | Description |
|---|---:|---|
| `half` | 16 bits | Half precision |
| `bfloat` | 16 bits | Reduced precision, larger numerical range than `half` |
| `float` | 32 bits | Single precision |
| `double` | 64 bits | Double precision |
| `x86_fp80` | 80 bits | x86 extended precision |
| `fp128` | 128 bits | Quadruple precision |
| `ppc_fp128` | 128 bits | PowerPC double-double precision |


```llvm
define i32 @main() {
entry:
    %a = alloca float  ; 32-bit floating-point number
    %b = alloca double ; 64-bit floating-point number

    store float 1.5, ptr %a
    store double 3.125, ptr %b

    ret i32 0
}
```

---

**Next:** [Functions](./functions.md) | [Command-Line-Arguments](./command-line-arguments.md)
