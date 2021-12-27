## In Progress
* ***[demo]*** XAudio2 demo application (DSP + visualization)
* ***[zmath lib]*** High-performance, SIMD math library for game developers (fully cross-platform and standalone)

## Scheduled
* ***[demo]*** Larger Mesh Shader demo that renders a lot of geometry and looks nice
* ***[demo]*** Style transfer demo using DirectML
* ***[demo]*** DirectX 12 Video API bindings and demo application (decoding and playback of h.264 video streams)
* ***[tracy lib]*** Extend Tracy Profiler markers API (callstacks)
* ***[graphics lib]*** Handle window resizes and fullscreen mode
* ***[cbullet lib]*** Add some missing functionality (convex sweep test, more functions for some constraint types)

## In Planning
* ***[game]*** First complete mini-game

---

## Completed
#### Sample Applications
* [mesh shader test](https://github.com/michal-z/zig-gamedev/tree/main/samples/mesh_shader_test)
* [simple raytracer](https://github.com/michal-z/zig-gamedev/tree/main/samples/simple_raytracer)
* [physically based rendering](https://github.com/michal-z/zig-gamedev/tree/main/samples/physically_based_rendering)
* [DirectML convolution test](https://github.com/michal-z/zig-gamedev/tree/main/samples/directml_convolution_test)
* [audio playback test](https://github.com/michal-z/zig-gamedev/tree/main/samples/audio_playback_test)
* [simple3d](https://github.com/michal-z/zig-gamedev/tree/main/samples/simple3d)
* [textured quad](https://github.com/michal-z/zig-gamedev/tree/main/samples/textured_quad)
* [vector graphics test](https://github.com/michal-z/zig-gamedev/tree/main/samples/vector_graphics_test)
* [triangle](https://github.com/michal-z/zig-gamedev/tree/main/samples/triangle)
* [Physics demo](https://github.com/michal-z/zig-gamedev/tree/main/samples/bullet_physics_test) (rigid body dynamics, constraints, ray casts, educational physics experiments)

#### Libraries
* DirectX 12 helper library (graphics)
* Vector math library
* PIX markers API for GPU profiling
* Tracy markers API for CPU profiling
* [C API for Bullet physics](https://github.com/michal-z/zig-gamedev/blob/main/external/src/cbullet.h) as a standalone library that can be used by any project