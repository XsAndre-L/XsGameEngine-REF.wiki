# XsGameEngine-REF wiki

The XsGameEngine-REF is a public repository with Projects that can be used as a reference to start developing C++ game engines.
Please note that I'm far from a pro and any line of code in this project could be wrong as far as I know, I'm learning to build game engines step by step.

***

## Build Instructions
`
git clone --recurse-submodules https://github.com/XsAndre-L/XsGameEngine-REF.git
` 
- Open Visual Studio and "Open a local folder"
- Select the repository directory
- Wait for CMake configuration to complete
- Right Click root CMakeLists.txt file and build
  if it fails to build, build again
- After a successful build, run the root CMakeLists.txt file as the startup file.

> Note:
> Make sure that VULKAN_SDK environment variable is set accurately.

## Project List
### XsGameEngine[ReferenceProject]
This project is the largest reference I've built that resembles a sliver of a game engine, this project will be updated as I learn more about game engines.

What I still need to learn and implement for a reference:
- Needs correct memory management for Vulkan Renderer
- Needs OpenGL support for reference to running multiple Render APIs 
- Needs correct implementation of Layers
- a lot of Graphic coding concepts like a grid in 3D space and Skybox and others

