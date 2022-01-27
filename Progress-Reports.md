## January 2022
* 174 commits (1,127 in total)
* [zmath lib 0.2](https://github.com/michal-z/zig-gamedev/blob/main/libs/common/zmath.zig) is ready
  * Much improved API
  * Support for many common matrix operations
  * Support for many common quaternion operations
  * More, fast, SIMD trigonometry functions (atan, atan2, asin, acos)
  * Support for vector width 16 (4 x SIMDx4, 2 x SIMDx8, SIMDx16)
* Implemented 6 [intro applications](https://github.com/michal-z/zig-gamedev/tree/main/samples/intro) for people wanting to learn how to use the framework
* Implemented [rasterization sample application](https://github.com/michal-z/zig-gamedev/tree/main/samples/rasterization)

## December 2021
* 154 commits (943 in total)
* Implemented [mesh shader test](https://github.com/michal-z/zig-gamedev/tree/main/samples/mesh_shader_test)
* Implemented [audio lib](https://github.com/michal-z/zig-gamedev/blob/main/libs/common/audio.zig) with support for playing audio streams and sound effects (can decode most audio formats *.mp3, *.flac, *.ogg, *.wav and more)
* Working on [audio experiments](https://github.com/michal-z/zig-gamedev/tree/main/samples/audio_experiments) sample application - currently it plays music (with reverb on/off) and sound effects - next step is to add visualization and custom DSP
* Working on high-performance, SIMD math library called [zmath](https://github.com/michal-z/zig-gamedev/blob/main/libs/common/zmath.zig) (fully cross-platform and standalone)
* Added some missing definitions in d3d12.zig (contributed by [Giuseppe Modarelli](https://github.com/gmodarelli))

## November 2021
* 171 commits (773 in total)
* Implemented [cbullet](https://github.com/michal-z/zig-gamedev/#cbullet-lib) - C API for Bullet Physics SDK
* Implemented [physics demo](https://github.com/michal-z/zig-gamedev/tree/main/samples/bullet_physics_test)
* Added XAudio2 API bindings
* Graphics lib will now select highest performance GPU during initialization (contributed by [Giuseppe Modarelli](https://github.com/gmodarelli))
* zig-gamedev v0.2.0 with above changes has been released - source code and prebuilt binaries are [here](https://github.com/michal-z/zig-gamedev/releases)

## October 2021
* 205 commits (571 in total)
* First public release ([zig-gamedev-bin-v0.1.0.7z](https://github.com/michal-z/zig-gamedev/releases/download/v0.1.0/zig-gamedev-bin-v0.1.0.7z))
* 8 sample applications (pbr, raytracing, low-level audio playback using WASAPI, DirectML convolution, vector graphics and more)
* 4 libraries (graphics lib, vectormath lib, tracy lib, pix lib)

## July, August, September 2021
* 366 commits
* Working on the project in private repo
* API bindings for D3D12, DirectML, Direct2D, DirectWrite, WASAPI done by hand
* Building framework and demo applications from scratch
