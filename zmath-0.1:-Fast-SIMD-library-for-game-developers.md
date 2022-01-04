## Introduction

[Zig programming language](https://ziglang.org/) does not support operator overloading instead it provides [builtin Vector types](https://ziglang.org/documentation/master/#Vectors).

```zig
const F32x4 = @Vector(4, f32);
const F32x4 = @Vector(4, f32);

const v0 = F32x4{ 1.0, 2.0, 3.0, 4.0 };
const v1 = F32x4{ 1.0, 2.0, 3.0, 4.0 };
const v = v0 + v1;
```