## March 2023
* [zopengl](https://github.com/michal-z/zig-gamedev/tree/main/libs/zopengl):
  * Added support for OpenGL ES 2.0 (contributed by [Chris Heyes](https://github.com/hazeycode))

## February 2023
* Added [zopengl](https://github.com/michal-z/zig-gamedev/tree/main/libs/zopengl) with support for OpenGL 3.3 (Core Profile)
* Added [zsdl](https://github.com/michal-z/zig-gamedev/tree/main/libs/zsdl) (WIP) - bindings for SDL2
* Added [zflecs](https://github.com/michal-z/zig-gamedev/tree/main/libs/zflecs) (WIP) - bindings for [flecs](https://github.com/SanderMertens/flecs) ECS
* Added [minimal sdl](https://github.com/michal-z/zig-gamedev/tree/main/samples/minimal_sdl) sample application (SDL2 + OpenGL 3.3)
* Massive build system refactor, we now compile all packages only once and share artifacts between all sample apps, tests and benchmarks
* Improved and simplified all our build scripts, adapted to the latest Zig build API
* [zgui](https://github.com/michal-z/zig-gamedev/tree/main/libs/zgui):
  * Exposed `beginPopupContextItem()` (contributed by [foxnne](https://github.com/foxnne))
  * Exposed advanced primitive reserve/write API (contributed by [Jack](https://github.com/Jack-Ji))
  * Exposed `pushTextWrapPos()` and `popTextWrapPos()` (contributed by [Aksel Hjerpbakk](https://github.com/Avokadoen))
  * Exposed API for getting current index from `DrawList` (contributed by [Jack](https://github.com/Jack-Ji))
  * Exposed API for getting white UV from atlas (contributed by [Jack](https://github.com/Jack-Ji))
  * `zgui` can now be compiled as a shared library (contributed by [Casey Banner](https://github.com/kcbanner))
* [zmath](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmath):
  * Added `prefer_determinism` build option
  * Fixed `zmath.inverse()` which could return zero matrix in some cases (contributed by [Jack](https://github.com/Jack-Ji))
* [zbullet](https://github.com/michal-z/zig-gamedev/tree/main/libs/zbullet):
  * Added `Body.setCollisionFlags()` (contributed by [Andreas Arvidsson](https://github.com/chip2n))
  * Added missing friction functions: `setRollingFriction()`, `setSpinningFriction()` and `setAnisotropicFriction()` (contributed by [Andreas Arvidsson](https://github.com/chip2n))
* [zstbi](https://github.com/michal-z/zig-gamedev/tree/main/libs/zstbi):
  * Added `Image.createEmpty()`
  * Added `Image.writeToFn()` (contributed by [foxnne](https://github.com/foxnne))
  * Renamed `Image.init()` -> `Image.loadFromFile()`
  * Renamed `Image.initFromData()` -> `Image.loadFromMemory()`
  * Updated [stb_image](https://github.com/nothings/stb/blob/master/stb_image.h) to the latest version (2.28)
* [zmesh](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmesh):
  * Updated [meshoptimizer](https://github.com/zeux/meshoptimizer) to the latest version (contributed by [Giuseppe Modarelli](https://github.com/gmodarelli))
  * Exposed `simplify()` and `simplifySloppy()` (contributed by [Giuseppe Modarelli](https://github.com/gmodarelli))
* [bindless](https://github.com/michal-z/zig-gamedev/tree/main/samples/bindless):
  * Demo now uses `zmesh.opt.simplifySloppy()` to create LODs (contributed by [Giuseppe Modarelli](https://github.com/gmodarelli))
  * Demo now uses .DDS textures with pre-generated mipmaps (contributed by [Giuseppe Modarelli](https://github.com/gmodarelli))
* [zd3d12](https://github.com/michal-z/zig-gamedev/tree/main/libs/zd3d12):
  * Added support for decoding .DDS textures (contributed by [Giuseppe Modarelli](https://github.com/gmodarelli))

## January 2023
* Released [zphysics](https://github.com/michal-z/zig-gamedev/tree/main/libs/zphysics) v0.0.4
* Released [Jolt Physics C](https://github.com/michal-z/zig-gamedev/tree/main/libs/zphysics/libs) v0.0.4
* Modified D3D12 samples so that it is now possible to run and build them also on Linux (Wine + VKD3D-Proton 2.8)
* Re-wrote [minimal d3d12](https://github.com/michal-z/zig-gamedev/tree/main/samples/minimal_d3d12) sample application. It now has no dependencies except Win32/D3D12 bindings. It can be **run and developed also on Linux**.
* (Re-)Added [audio playback test](https://github.com/michal-z/zig-gamedev/tree/main/samples/audio_playback_test) sample application (DirectX 12, WASAPI)
* (Re-)Added [audio experiments](https://github.com/michal-z/zig-gamedev/tree/main/samples/audio_experiments) sample application (DirectX 12, XAudio2)
* (Re-)Added [directml convolution test](https://github.com/michal-z/zig-gamedev/tree/main/samples/directml_convolution_test) sample application (DirectX 12, DirectML)
* (Re-)Added [zxaudio2](https://github.com/michal-z/zig-gamedev/tree/main/libs/zxaudio2) helper library for XAudio2
* [zaudio](https://github.com/michal-z/zig-gamedev/tree/main/libs/zaudio):
  * Added `AudioBuffer` which is a higher-level `DataSource` and can be used to create sounds from memory
* [zgui](https://github.com/michal-z/zig-gamedev/tree/main/libs/zgui):
  * Added `getItemRectMax()` and `getItemRectMin()` functions (contributed by [Yusuf Bera Ertan](https://github.com/yusdacra))
  * Updated 'dear imgui' to the latest version (1.89.2)
  * Added `addInputCharactersUTF8()` + some minor fixes (contributed by [Aksel Hjerpbakk](https://github.com/Avokadoen))
  * Exposed `isMouseDoubleClicked()`, `setKeyboardFocusHere()`, `beginPopupContextWindow()` and `setItemDefaultFocus()` (contributed by [Aksel Hjerpbakk](https://github.com/Avokadoen))
  * Exposed `setClipboardText()` and `getClipboardText()` (contributed by [Yusuf Bera Ertan](https://github.com/yusdacra))
* [zwin32](https://github.com/michal-z/zig-gamedev/tree/main/libs/zwin32):
  * Updated binaries to the latest versions (D3D12Core, XAudio2, DirectML, dxc compiler etc.)
  * Added latest interfaces to `d3d12.zig` (`IDevice11`, `IGraphicsCommandList9`, etc.)
  * Updated bindings to use `packed struct(UINT)` for 'flag types' (instead of just `UINT`)
  * Code re-org, moved `kernel32`, `user32`, etc. to a single namespace (`w32.zig`).
  * Added `dxc` (HLSL shader compiler) binaries for Linux
* [zd3d12](https://github.com/michal-z/zig-gamedev/tree/main/libs/zd3d12):
  * Upload heap capacity is now a build option (contributed by [Giuseppe Modarelli](https://github.com/gmodarelli))
  * Added `IDXGIAdapter3` to `dxgi.zig` (contributed by [Giuseppe Modarelli](https://github.com/gmodarelli))
* [zstbi](https://github.com/michal-z/zig-gamedev/tree/main/libs/zstbi):
  * Added support for image writing and resizing (contributed by [Yusuf Bera Ertan](https://github.com/yusdacra))
* [zmath](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmath):
  * Added `getScaleVec()` and `getRotationQuat()` to `zmath.util` (contributed by [Jack](https://github.com/Jack-Ji))
  * Added `orthographicLhGl()`, `orthographicRhGl()`, `orthographicOffCenterLhGl()`, `orthographicOffCenterRhGl()` and `perspectiveFovLhGl()` (contributed by [castholm](https://github.com/castholm))

## November, December 2022
* [zgpu](https://github.com/michal-z/zig-gamedev/tree/main/libs/zgpu):
  * Significantly reduced Dawn (WebGPU) binaries, for example, `dawn.lib` went from 123 MB to 39 MB on Windows
  * Updated Dawn binaries, they are now build from the latest source code as of 2022.11.04
* [zphysics](https://github.com/michal-z/zig-gamedev/tree/main/libs/zphysics):
  * Released [JoltC v0.0.2](https://github.com/michal-z/zig-gamedev/tree/main/libs/zphysics/libs) C bindings for [Jolt Physics C++](https://github.com/jrouwe/JoltPhysics), we have basically re-written our initial implementation, it is now safer, more readable and there is less code
  * A lot of work has been done on [Zig bindings](https://github.com/michal-z/zig-gamedev/blob/main/libs/zphysics/src/zphysics.zig) for Jolt Physics C++, zphysics v0.0.2 will be released soon
  * Released small physics demo as a POC (Zig + Jolt Physics), see [here](https://twitter.com/MichalZiulek/status/1597603755327131648) and [here](https://github.com/michal-z/zig-gamedev/tree/main/samples/physics_test_wgpu)
* [zaudio](https://github.com/michal-z/zig-gamedev/tree/main/libs/zaudio):
  * Version 0.9.2 has been released with some API cleanups and simplifications
  * [miniaudio](https://github.com/mackron/miniaudio) has been updated to the latest version
* [zglfw](https://github.com/michal-z/zig-gamedev/tree/main/libs/zglfw):
  * Version 0.5.2 has been released with more complete and simpler API
* [zgui](https://github.com/michal-z/zig-gamedev/tree/main/libs/zgui):
  * Updated [dear imgui](https://github.com/ocornut/imgui) and [implot](https://github.com/epezent/implot) to the latest versions
  * Exposed modal popup API
  * Exposed viewport fields
  * Exposed Table API
  * Exposed color functions
  * Exposed API for managing custom `DrawList`s
  * Thanks to [Jack](https://github.com/Jack-Ji) and [Pyrolistical](https://github.com/Pyrolistical) for contributions
* DirectX 12 libraries and demos have been finally ported to Zig stage3 compiler:
  * This required a significant re-write of our Win32 bindings (COM interfaces in particular)
  * [Raytracing](https://github.com/michal-z/zig-gamedev/blob/main/samples/simple_raytracer) demo is back
  * [Mesh shader](https://github.com/michal-z/zig-gamedev/blob/main/samples/mesh_shader_test) demo is back
  * [Rasterization](https://github.com/michal-z/zig-gamedev/blob/main/samples/rasterization) in slow motion demo is back
  * [Bindless](https://github.com/michal-z/zig-gamedev/blob/main/samples/bindless) demo is back
* [zmath](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmath):
  * Version 0.9.5 has been released with minor fixes and a new `util` module (contributed by [Anders Elfgren](https://github.com/Srekel))

## September, October 2022
* [zgpu v0.9](https://github.com/michal-z/zig-gamedev/tree/main/libs/zgpu) has been released:
  * This release provides stable API (only minor breaking changes are possible from now on)
  * Dawn binaries are now fetched as a submodule using Git LFS (no more `curl` dependency)
  * Small fixes and API improvements
* [zgui v0.9](https://github.com/michal-z/zig-gamedev/tree/main/libs/zgui) has been released:
  * This release provides stable API (only minor breaking changes are possible from now on)
  * Added DrawList API
  * Added Menus, Tabs and Popups
  * Plot API has been refactored and now exposes much more features
  * Small fixes and API improvements
* [zaudio v0.9](https://github.com/michal-z/zig-gamedev/tree/main/libs/zaudio) has been released:
  * This release provides stable API (only minor breaking changes are possible from now on)
  * Removed translate-c dependency
  * Small fixes and API improvements
* [zmath v0.9](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmath) has been released:
  * This release provides stable API (only minor breaking changes are possible from now on)
  * Removed all workarounds for compiler bugs
  * Added `qidentity()`
  * Small fixes and API improvements
* [zstbi v0.9](https://github.com/michal-z/zig-gamedev/tree/main/libs/zstbi) has been released:
  * This release provides stable API (only minor breaking changes are possible from now on)
  * Completely redesigned API
* [zmesh v0.9](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmesh) has been released:
  * This release provides stable API (only minor breaking changes are possible from now on)
  * Small fixes and API improvements
* Added [zjobs v0.1](https://github.com/michal-z/zig-gamedev/tree/main/libs/zjobs) - generic job queue implementation (contributed by [Garett Bass](https://github.com/garettbass))
* Added [instanced pills (wgpu)](https://github.com/michal-z/zig-gamedev/tree/main/samples/instanced_pills_wgpu) sample application (contributed by [Pyrolistical](https://github.com/Pyrolistical))
* Added [layers (wgpu)](https://github.com/michal-z/zig-gamedev/tree/main/samples/layers_wgpu) sample application (contributed by [Pyrolistical](https://github.com/Pyrolistical))
* [gui test (wgpu)](https://github.com/michal-z/zig-gamedev/tree/main/samples/gui_test_wgpu) has been extended to test DrawList API and Plot API
* [zglfw](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmesh) exposes more functionality now
* Improved root `build.zig`
* [Jolt Physics C bindings](https://github.com/michal-z/zig-gamedev/blob/main/libs/zphysics/libs/JoltC/JoltC.h) expose much more functionality now
* Added [system-sdk](https://github.com/michal-z/zig-gamedev/tree/main/libs/system-sdk) - minimal package that contains all system dependencies for Windows, macOS and Linux
* Removed all symlinks from the project

## August 2022
* All cross-platform demos and libs are now compatible with Zig stage3 compiler
* `zgui` has been extracted from `zgpu` and is now a separate lib
* `zstbi` has been extracted from `zgpu` and is now a separate lib
* All submodules have been removed from the project (for easier vendoring)
* Added `zglfw` - simple and lightweight GLFW 3.3.8 bindings with no translate-c dependency (functional but not yet complete)
* Added [JoltC](https://github.com/michal-z/zig-gamedev/tree/main/libs/zjolt/libs/JoltC) - C bindings for excellent [Jolt Physics](https://github.com/jrouwe/JoltPhysics) (still WIP)
* Added text editing widgets to `zgui`
* [Connor Rowland](https://github.com/ckrowland) added [ImPlot](https://github.com/epezent/implot) support to `zgui` (thanks!)
* [Chris Heyes](https://github.com/hazeycode) helped with `JoltC` (thanks!)

## July 2022
* [zgpu v0.2](https://github.com/michal-z/zig-gamedev/tree/main/libs/zgpu) has been released:
  * Added very lightweight, single file, zero-overhead [WebGPU bindings](https://github.com/michal-z/zig-gamedev/blob/main/libs/zgpu/src/wgpu.zig)
  * Added [zgui](https://github.com/michal-z/zig-gamedev/blob/main/libs/zgpu/src/zgui.zig) - bindings for [dear imgui](https://github.com/ocornut/imgui) library with nice and easy to use interface
* Implemented [gui test (wgpu)](https://github.com/michal-z/zig-gamedev/tree/main/samples/gui_test_wgpu) sample application
* [zaudio v0.2](https://github.com/michal-z/zig-gamedev/tree/main/libs/zaudio) has been released:
  * Node graphs
  * Audio filters (low-pass, high-pass, notch, peak, low shelf, high shelf, delay)
  * Data sources (waveform generators, noise generators)
  * API cleanups and improvements
* Implemented [audio experiments (wgpu)](https://github.com/michal-z/zig-gamedev/tree/main/samples/audio_experiments_wgpu) sample application ([video](https://youtu.be/UvNJn2Ok16w))

## June 2022
* Implemented [bullet physics test (wgpu)](https://github.com/michal-z/zig-gamedev/tree/main/samples/bullet_physics_test_wgpu) demo which features fast multi-threaded physics and cross-platform graphics
* Released [cbullet v0.2](https://github.com/michal-z/zig-gamedev/tree/main/libs/zbullet) and [zbullet v0.2](https://github.com/michal-z/zig-gamedev/tree/main/libs/zbullet)
* Released [zaudio v0.1](https://github.com/michal-z/zig-gamedev/tree/main/libs/zaudio) - Zig bindings for great [miniaudio](https://github.com/mackron/miniaudio) library
* Added [audio experiments (wgpu)](https://github.com/michal-z/zig-gamedev/tree/main/samples/audio_experiments_wgpu) demo - cross-platform audio, graphics, audio filters, zmath FFT, etc. (WIP)
* Implemented [zmath benchmarks](https://github.com/michal-z/zig-gamedev/blob/main/libs/zmath/src/benchmark.zig)
* Added [zgui](https://github.com/michal-z/zig-gamedev/blob/main/libs/zgpu/src/zgui.zig) - Zig friendly bindings for imgui library (WIP)
* Updated dependencies - Tracy 0.8.2, imgui 1.88, latest mach-glfw and mach-gpu
* Added few helper functions to [zmath](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmath) for better ergonomics
  * `orthographicOffCenterLh()` and `orthographicOffCenterRh()` contributed by [Michaël Larouche](https://github.com/mlarouche)
* More Win32 bindings contributed by [Chris Heyes](https://github.com/hazeycode)

## May 2022
* Implemented [physically based rendering (wgpu)](https://github.com/michal-z/zig-gamedev/tree/main/samples/physically_based_rendering_wgpu) demo
* Implemented [textured quad (wgpu)](https://github.com/michal-z/zig-gamedev/tree/main/samples/textured_quad_wgpu) demo
* Added [zpool](https://github.com/michal-z/zig-gamedev/tree/main/libs/zpool) library - generic pool & handle implementation (contributed by [Garett Bass](https://github.com/garettbass))
* Cleanups, improvements and new features in [zgpu](https://github.com/michal-z/zig-gamedev/tree/main/libs/zgpu):
  * Completed our GPU mipmap generator
  * We now use [zpool](https://github.com/michal-z/zig-gamedev/tree/main/libs/zpool) for resource pools and handles (contributed by [Garett Bass](https://github.com/garettbass))
  * Simplified structure of the package (single folder)
  * Added `zgpu.util` namespace which contains helper functions
* Refactored our build system, build options and package dependencies handling
* Added few helper functions to [zmath](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmath) for better ergonomics
* [zbullet](https://github.com/michal-z/zig-gamedev/tree/main/libs/zbullet) now uses multi-threading by default
* Added [bullet physics test (wgpu)](https://github.com/michal-z/zig-gamedev/tree/main/samples/bullet_physics_test_wgpu) demo which will showcase fast multi-threaded physics and cross-platform graphics (WIP)
* [zmesh](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmesh) got full bindings to [cgltf](https://github.com/jkuhlmann/cgltf) library ([zcgltf](https://github.com/michal-z/zig-gamedev/blob/main/libs/zmesh/src/zcgltf.zig))
* [zmesh.Shape](https://github.com/michal-z/zig-gamedev/blob/main/libs/zmesh/src/Shape.zig) can now use 16-bit or 32-bit indices (set via build option)

## April 2022
* zig-gamedev got new, fully cross-platform renderer based on WebGPU (uses [mach/gpu](https://github.com/hexops/mach/tree/main/gpu) bindings and its great build script).
* Added [zgpu](https://github.com/michal-z/zig-gamedev/tree/main/libs/zgpu), our helper library for working with WebGPU. Currently it provides:
  * handle-based resource pools
  * uniform buffer pool for efficient CPU -> GPU transfers
  * GPU-based mipmap generator (in the works)
* Added [triangle (wgpu)](https://github.com/michal-z/zig-gamedev/tree/main/samples/triangle_wgpu) sample application (works on Windows, Linux and MacOS).
* Added [procedural mesh (wgpu)](https://github.com/michal-z/zig-gamedev/tree/main/samples/procedural_mesh_wgpu) sample application (works on Windows, Linux and MacOS).
* [zmesh v0.2](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmesh) released (cross-platform and standalone).
* [ztracy](https://github.com/michal-z/zig-gamedev/tree/main/libs/ztracy) got fibers support (contributed by [Brian Gold](https://github.com/briangold)).

## March 2022
* [zmath v0.3](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmath) released (cross-platform and standalone)
* [zbullet v0.1](https://github.com/michal-z/zig-gamedev/tree/main/libs/zbullet) released (cross-platform and standalone)
* [zmesh v0.1](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmesh) released (cross-platform and standalone)
* [znoise v0.1](https://github.com/michal-z/zig-gamedev/tree/main/libs/znoise) released (cross-platform and standalone)
* [zenet](https://github.com/michal-z/zig-gamedev/tree/main/libs/zenet) released (cross-platform and standalone)
* [ztracy](https://github.com/michal-z/zig-gamedev/tree/main/libs/ztracy) now exposes full Tracy profiler C API and is easier to use (cross-platform and standalone)
* Added [procedural mesh](https://github.com/michal-z/zig-gamedev/tree/main/samples/procedural_mesh) sample application
* Added [minimal d3d12](https://github.com/michal-z/zig-gamedev/tree/main/samples/minimal_d3d12) sample application
* Added [network_test](https://github.com/michal-z/zig-gamedev/tree/main/samples/network_test) sample application
* Completed [intro 6](https://github.com/michal-z/zig-gamedev/blob/main/samples/intro) sample application
* Added top level 'test step', `zig build test` runs all project tests

## February 2022
* [zmath 0.3 (wip)](https://github.com/michal-z/zig-gamedev/tree/main/libs/zmath)
  * Added Fast Fourier Transform functions - fft(), ifft() + extensive test coverage
  * Added few missing matrix functions (contributed by [Chris Heyes](https://github.com/hazeycode))
* [zbullet 0.1 (wip)](https://github.com/michal-z/zig-gamedev/tree/main/libs/zbullet)
  * Builds on top of our cbullet C API and provides Zig bindings for Bullet Physics SDK
  * Added [intro 6 (wip)](https://github.com/michal-z/zig-gamedev/blob/main/samples/intro/src/intro6.zig) which shows how to use it
  * Uses Zig General Purpose Allocator for all memory allocations inside Bullet
* All libraries have been divided into standalone packages (it is now much easier for the users to take only selected components)
* Added short READMEs for all libraries
* Added top level build script
  * `zig build` builds all sample applications and places them in `zig-out/bin` folder
  * `zig build <sample_name>` builds sample applications named <sample_name>
  * Removed batch files which are not needed anymore
* Added a lot of D3D11 bindings (contributed by [Chris Heyes](https://github.com/hazeycode))
* Cleaned up error handling code (contributed by [Chris Heyes](https://github.com/hazeycode))
* Added visualization to [audio experiments](https://github.com/michal-z/zig-gamedev/tree/main/samples/audio_experiments) sample application (still wip)
* Direct2D and DirectWrite is now an optional dependency - first step for Linux compatibility (Wine)

## January 2022
* 174 commits (1,127 in total)
* [zmath lib 0.2](https://github.com/michal-z/zig-gamedev/blob/main/libs/common/zmath.zig) is ready
  * Much improved API
  * Support for common matrix operations
  * Support for common quaternion operations
  * More fast SIMD trigonometry functions (atan, atan2, asin, acos)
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
