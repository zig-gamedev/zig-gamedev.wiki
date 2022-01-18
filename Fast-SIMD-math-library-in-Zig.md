## Introduction

[Zig programming language](https://ziglang.org/) does not support operator overloading, instead, it provides [builtin Vector types](https://ziglang.org/documentation/master/#Vectors).

```zig
const F32x4 = @Vector(4, f32);

const v0 = F32x4{ 1.0, 2.0, 3.0, 4.0 };
const v1 = F32x4{ 1.0, 2.0, 3.0, 4.0 };

const v = v0 + v1;
```

When compiled to x86_64 with ```zig build -Dcpu=x86_64 -Drelease-fast=true``` above code will map to single SIMD instruction:
```asm
addps xmm0, xmm1
```

This is very nice because we get fast SIMD code without using CPU specific intrinsics. Furthermore, when we extend our code to:

```zig
const F32x8 = @Vector(8, f32);

const v0 = F32x8{ 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0 };
const v1 = F32x8{ 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0 };

const v = v0 + v1;
```

and compile with ```zig build -mcpu x86_64 -O ReleaseFast``` we get:
```asm
addps xmm0, xmm2
addps xmm1, xmm3
```
So, we have extended our vector width from 4 to 8 and our code is still very efficient. Target architecture does not natively support vector width 8 so compiler generated 2 x SIMDx4 code.

When we compile above code with ```zig build -Dcpu=x86_64+avx -Drelease-fast=true``` we get:
```asm
vaddps ymm0, ymm0, ymm1
```

AVX extension adds native support for vector width 8 and compiler takes advantage of this fact generating only single instruction. Of course Zig supports all fundamental operators, not only '+'.

Above concepts are very powerful because they allow us to write generic SIMD code that will compile to multiple vector widths and multiple CPU architectures.

## Overview

**zmath** library builds on top of Zig provided features and adds higher level functionality useful for game developers. Few fundamental types are provided ```F32x4```, ```F32x8```, ```F32x16```, ```Boolx4```, ```Boolx8``` and ```Boolx16```. List of all provided functions can be found [here](https://github.com/michal-z/zig-gamedev/blob/main/libs/common/zmath.zig). I have investigated assembly code for each function and when compiler generated version wasn't efficient I have provided faster inline assembly for x86_64 architecture.

Functions are divided into several classes:

**1. Initialization functions**
```zig
const zm = @import("zmath.zig");

const v4 = zm.f32x4(1.0, 2.0, 3.0, 4.0);
const v8 = zm.f32x8(1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0);

const v = v4 * v4;
const b = v > v4; // b is a Boolx4 vector

var vv4 = zm.load(mem[0..], F32x4, 3); // load 3 components from memory, fourth component will be set to 0
var vv8 = zm.load(mem[32..], F32x8, 2); // load 2 components from memory and put them into F32x8
var vv16 = zm.load(mem[64..], F32x16, 7); // load 7 components from memory and put them into F32x16

// process data...
vv4 = zm.sin(vv4);
vv8 = zm.saturate(vv8);
vv16 = zm.cos(vv16);

zm.store(mem[0..], vv4, 3); // store 3 components
zm.store(mem[32..], vv8, 8); // store 8 components
zm.store(mem[64..], vv16, 0); // store all vector components (16 in this case) 
```

**2. Functions that work on all vector components**

Each function from this class can work with either ```F32x4``` or ```F32x8``` type.

```zig
const zm = @import("zmath.zig");

const v4 = zm.sin(zm.f32x4(1.0, 2.0, 3.0, 4.0));
const v8 = zm.sin(zm.f32x8(1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0));
```

When compiled with ```zig build -O ReleaseFast -mcpu x86_64``` we get efficient SIMDx4 assembly for the first invocation and 2 x SIMDx4 assembly for the second invocation. When we compile for AVX capable CPUs we get SIMDx4 code for the first invocation and SIMDx8 for the second one.

Comparison functions from this class, for example, ```isNearEqual``` always return BoolxN vector and perform comparisons per component.

**3. Functions that work on N components of F32x4 type**

Those functions treat F32x4 type as 2D, 3D or 4D vector. Number in the function name suffix tells us how many components are used. For example, ```dot2``` performs dot product operation treating vectors as 2D. ```cross3``` function uses x, y, z components to perform cross product operation.

Comparison functions, for example, ```isLess3``` compare 3 components of two vectors and return single boolean value (```true``` is returned when all 3 components are less).

## Summary

The goal of the **zmath** library is to provide efficient and easy to use math functions. Thanks to Zig built in Vector types we can write readable and efficient code that uses SIMD capabilities of target architecture. Note that, the library is in very early stage of development. Higher level types like matrices and quaternions will be added in the future versions.

Example code:
```zig
const zm = @import("zmath.zig");

// Compute distance from line defined by two points (`line_pt0`, `line_pt1`) to point (`pt`)
const pt_vec = pt - line_pt0;
const line_vec = line_pt1 - line_pt0;
const scale = zm.dot3(pt_vec, line_vec) / zm.lengthSq3(line_vec);
const distance = zm.length3(pt_vec - line_vec * scale);
```