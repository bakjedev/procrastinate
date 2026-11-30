# procrastinate

little engine i'm working on. mostly a renderer at this point.

![Shaded scene](https://bakje.dev/assets/images/gpu_driven/shaded.jpg)

**[More info on bakje.dev](https://bakje.dev/projects/gpudriven.html)**

## Features
- **GPU-driven rendering:** a compute shader generates VkDrawIndexedIndirectCommands per frame, rendering 636K objects in a single draw call at 60 FPS
- **Visibility buffer:** a pre-pass rasterizes triangle + draw IDs into a single uint32 per pixel (4 bytes/pixel), with a compute shader reconstructing attributes via manual barycentric interpolation with perspective correction
- **Frustum culling:** plane extraction from the view-projection matrix on the CPU and then a compute shader culling objects in parallel before writing to the indirect buffer
- **Core engine systems:** ECS (EnTT), glTF/OBJ mesh loading, input, resource management
- **Cross platform:** Linux and Windows

## Prerequisites
- Vulkan SDK
- CMake ≥ 3.28
- Ninja
- Clang
- `slangc` on your `PATH`

## Build
```
cmake --preset linux-release
cmake --build build/linux-release
```
*or windows-release, linux-debug, windows-debug*
