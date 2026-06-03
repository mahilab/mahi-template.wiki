The MAHI Lab (mainly Evan) has created several main libraries that take care of many of the cumbersome parts of code creation. These libraries are segmented so that you can include just what you need in your library or experiment. The available libraries you will likely use are named with the convention mahi-{descriptor} and are described below

  * **[mahi-util][1]**: basic utilities necessary for most programs, i.e. command-line arguments support, logging, time, etc.
  * **[mahi-com][2]**: communication protocols, i.e. serial, TCP, UDP, MelShare, etc.
  * **[mahi-daq][3]**: to interface with many daqs we have in the lab, i.e. [Qaunser Q2][5], [Quanser Q8][6], [NI myRIO][7], [Sensoray][8]
  * **[mahi-gui][4]**: to make guis for any application including real-time plotting, experiment interface, hardware dashboards, etc.

You might not need to directly edit the libraries above, but it is good to know how to find them and navigate through them so that you can use them effectively. Also, the examples provided in these libraries are a great resource to see how the features work, so it is nice to have those available.

---
## Getting started

There are several ways to download and install all of the software you need to get started. One of the easiest ways to get started is to use **Chocolatey**.

## Chocolatey

To get started, download and install [Chocolatey][9], a package manager for Windows similar to Linux's `apt-get`. Throughout this guide, we will use Chocolatey to install most of our needed software, *but a direct link will always be provided to download and install the software manually if you prefer*.

>**Note:** Always run Chocolatey from an **Administrator** Command Prompt or PowerShell terminal. You can do this by right-clicking the Desktop, Start Menu, or Taskbar icon for the terminal and choosing `Run as Administrator`. Also, when installing command-line tools, it may be necessary to restart your terminal before the tool will become usable.

## Git

The first program we need is [Git](https://git-scm.com/downloads), which provides command-line source control and an interface to GitHub so you can download and keep up-to-date with mahi-libs. Download it using Chocolatey (`choco`):

```shell
> choco install git    # install git using Chocolatey
> git --version        # make sure Git was installed correctly
```

## CMake

mahi-libs uses a very popular tool called [CMake](https://cmake.org/) to handle the automatic generation of C/C++ build files from mahi-libs source code. These "build files" could be a number of things depending on the target hardware and/or compiler being used with mahi-libs. For example, when using Quanser hardware, mahi-libs must be compiled with Microsoft Visual C++ (MSVC), so we use CMake to generate a Visual Studio solution `.sln` file from mahi-libs source files. Likewise, when using National Instruments Linux Real-Time hardware, mahi-libs must be compiled using NI's GNU-based cross-compiler which is incompatible with MSVC or Visual Studio, so we generate a `.ninja` file to use with the cross-platform build tool Ninja. Go ahead and install CMake using `choco`:

```shell
> choco install cmake --installargs 'ADD_CMAKE_TO_PATH=System'    # install CMake, adding it to the system PATH
> cmake --version                                                 # make sure CMake was installed correctly
```
* restart your computer after installing cmake before running cmake --version

## Compiler

We recommend using MSVC as your C++ compiler. There are other options on Windows ([gcc](http://www.mingw.org/), [clang](clang.llvm.org/docs/index.html)), with each providing their own implementations, optimizations, and even some differing features, but most of our codebase has been developed with MSVC in mind.

You will need a compatible Microsoft Visual C++ (MSVC) compiler. While other compilers exist (MinGW, Clang, etc.), the majority of the hardware API's mahi-libs leverages were built with MSVC and thus can only be linked against under MSVC. You have two options for aquiring MSVC:

1. Download the the minimum required [build tools](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=BuildTools&rel=16) (recommended for mahi-lib-flavored [[VS Code|Setting up a Visual Stido Code IDE]])

Go to this [Microsoft Visual Studio Download Link](https://visualstudio.microsoft.com/downloads/), scroll down to "Tools for Visual Studio", and click "Build Tools for Visual Studio 2022" (or later than 2022 if this is in the future).

Build Tools for Visual Studio 2019 are located [here](https://github.com/mahilab/mahi-mpc/tree/8a6c2928b4b7d8d46d4fa5b88305b420e2b7daa2/misc) and should be used in projects that rely on CasADi due to compatibility. 

## Visual Studio Code (optional)
We recommend using [Visual Studio Code](https://code.visualstudio.com/) to do your code editing. It is an extremely popular code editor that works on Windows, Linux, and macOS, and has a ton of extensions and support so that you can do just about what ever you want in any language. 

```shell
> choco install vscode # install Visual Studio Code
> code --version       # make sure Visual Studio Code was installed properly
```
* after installing vscode, restart your computer before running code --version

> **Visual Studio Code** is a different product than **Visual Studio**! If you are installing Visual Studio Code without chocolatey, make sure you are getting **Visual Studio Code** (It is a blue icon) instead of Visual Studio (It has a purple icon).

We will touch more on the Visual Studio Code enviromnet in the section [[Setting up a Visual Studio Code IDE|Setting Up a Visual Studio Code IDE]].

### Next (optional): [[Setting up a Visual Studio Code IDE|Setting Up a Visual Studio Code IDE]]
### After: [[Building mahi-util|Building mahi-util]]







<!---

Detailed guides for using CMake to generate build files for you hardware will be presented later in this tutorial. For now, there are a few generic options you may wish to keep in mind:

|CMake Option|Effect|
|---|---|
|`MEL_STATIC`|Builds MEL as a static library (see bottom for details)|
|`DISABLE_LOG`|Disables MEL's built in error logging system|
|`EXAMPLES`|Builds MEL example applications|
|`MOVE_BINS`|Moves compiled binaries to top level of MEL in conventional `bin` and `lib` directories|
|`BUILD_DOC`|Builds MEL's HTML documentation ([Doxygen](http://www.stack.nl/~dimitri/doxygen/) must be installed)|

## Dynamic vs Static Compilation

By default, MEL is built as a dynamic library. On Windows, this is a `.dll` file, and on Linux it is a `.so` file. There are many reasons for this. First and foremost, MEL necessarily requires linkage to several external API libraries from different hardware vendors. By building MEL as a dynamic library, these libraries are bundled directly into MEL, meaning all you have to do is link you application against MEL. If you were to instead build MEL statically, you would also have to link your program against these external libraries, of which there may be several to keep track of. A second reason is that you will most likely use MEL for several different projects. Dynamic linkage allows you to share `MEL.dll` between all your projects and keep compile times and sizes at a minimum. Third, should the implementation of MEL functions change, you do not need to recompile your project; you simple need to swap the `MEL.dll` for the most recent version.

Of course, there are reasons you may want to compile MEL statically. For instance, if you want to keep your application to a single executable and require no dependency on `MEL.dll` you would link statically. Also, because there is some runtime overhead to linking dynamically, you may choose to compile statically if you are concerned with code execution and/or loading times (though the difference is likely imperceptible).

>**Note:** If you choose to compile and link MEL statically, you will need to read through MEL's `CMakeLists.txt` to figure out which libraries MEL is linking against, and link against these in your own application. In addition, your project MUST define the preprocessor variable `MEL_STATIC` (e.g. by adding `add_definitions(-DMEL_STATIC)` to your own `CMakeLists.txt`).

-->
[1]:https://github.com/mahilab/mahi-util
[2]:https://github.com/mahilab/mahi-com
[3]:https://github.com/mahilab/mahi-daq
[4]:https://github.com/mahilab/mahi-gui
[5]:https://www.quanser.com/products/q2-usb-data-acquisition-device/
[6]:https://www.quanser.com/products/q8-usb-data-acquisition-device/
[7]:https://www.ni.com/en-us/shop/engineering-education/portable-student-devices/myrio-student-embedded-device/what-is-myrio.html
[8]:http://www.sensoray.com/PCI_Express_digital_output_826.htm
[9]:https://chocolatey.org/install?_gl=1*oqy8ip*_ga*MTk4NzA1MDgzNy4xNzgwNTAwMjAx*_ga_0WDD29GGN2*czE3ODA1MDAyMDEkbzEkZzEkdDE3ODA1MDAyMTUkajQ2JGwwJGgw
