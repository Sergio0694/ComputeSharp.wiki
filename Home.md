Welcome to the **ComputeSharp** wiki! **ComputeSharp** is a .NET library to run C# code in parallel on the GPU through DX12 or D2D1 and dynamically generated HLSL compute shaders. The available APIs let you access GPU devices, allocate GPU buffers and textures, move data between them and the RAM, write compute shaders entirely in C# and have them run on the GPU. The goal of this project is to make GPU computing easy to use for all .NET developers! 🚀

## What can ComputeSharp do? ✨

Since an image is worth a thousand words, here's a screenshot of one of the pixel shaders (originally from [shadertoy.com](https://www.shadertoy.com/)), ported from GLSL to C# and running with **ComputeSharp** in a WinUI 3 sample app. You can use this library to create all sorts of things from scientific simulations, to animated backgrounds, audio visualizers and more! 🙌

<img src="https://user-images.githubusercontent.com/10199417/166105346-cdabcdf8-04f2-47b1-a5c5-bf59b49b6ee1.png" width='800' />

## Try out the sample app! 💻

The sample app is available in the Microsoft Store, showcasing several pixel shaders all powered by **ComputeSharp**!

<a href="https://www.microsoft.com/store/apps/9PDC095X3PKV"><img src="https://developer.microsoft.com/en-us/store/badges/images/English_get-it-from-MS.png" alt="Get it from Microsoft" width='280' /></a>

## Requirements 📐

Building and running **ComputeSharp** from the .NET solution filter has the following prerequisites:
- Visual Studio 2022 17.4
- .NET 7 SDK
- .NET Core 3.1 SDK
- .NET Framework 4.7.2 targeting pack
- Windows x64 or ARM64

Additionally, in order to also build and run all UWP and WinUI 3 projects, these components need to be installed:

- UWP development workload
- Windows 10 SDKs 17763 and 19041
- Windows App SDK extension for VS2022