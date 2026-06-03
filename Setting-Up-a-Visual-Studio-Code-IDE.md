### Previous: [[Getting Started|Getting Started]]

For mahi-lib based projects, we recommend using a lightweight text editor over full blown IDEs like Visual Studio or Eclipse. While these IDEs provide a number of features which are undoubtedly useful, it's is unlikely that you will benefit from the added complexity. Furthermore, it is very easy for your projects to become tightly integrated with the IDE itself, making future migrations difficult.

We recommend using [Visual Studio Code](https://code.visualstudio.com/) (not to be confused with [Visual Studio](https://visualstudio.microsoft.com/) proper). VS Code is similar to text editors like Sublime and Atom, but provides a number of features and extensions which make it well suited for small scale CMake based C++ development. 

Start by downloading [VS Code](https://code.visualstudio.com/):

```shell
> choco install vscode
```

Go ahead and download the [Ninja](https://ninja-build.org/) too if you don't already have it. This will make the integrated CMake experience better later on when we install the CMake Tools extension.

```shell
> choco install ninja
```

Now open VS Code! We recommended watching these [introductory videos](https://code.visualstudio.com/docs/getstarted/introvideos) before continuing.

### Required Extensions

There are three extensions you will need to develop effectively for C++:

1. **C/C++** - Extension from Microsoft offering code completion, IntelliSense, debugging, etc. ([documentation](https://code.visualstudio.com/docs/languages/cpp))

Note: For projects interfacing with CadADi, you need to use version 1.22.11 or earlier. I'd recommend during off Auto Update to ensure this does not change without your knowledge.

2. **CMake Tools** - Extension which integrates CMake with VS Code and C/C++ extension ([documentation](https://vector-of-bool.github.io/docs/vscode-cmake-tools/index.html#))
Note: For projects interfacing with CadADi, you need to use version 1.19.52 or earlier. I'd recommend during off Auto Update to ensure this does not change without your knowledge.

3. **CMake** - A simple syntax highlighter for CMake files

<!-- [[images/vs_code_ex.png|height = 150px]] -->
<!-- ![extensions](images/vs_code_ex.png) -->
<img alt="extensions" src="images/vs_code_ex.png" height="150px">

You may also choose to install a new theme. Good options include Dracula Official, One Dark Pro, and Material Theme.

### mahi-template usage

The [mahi-template](https://github.com/mahilab/mahi-template) is already configured to work with VS Code and the installed extensions. Make a local copy of the template anywhere you like and open the folder in VS Code. The main areas of interest are:

<img alt="extensions" src="images/vs_code.png">

- **CMake Tools** - A sidebar badge for the extension from which you can Configure, Build, Clean, etc. your project.
- **Variant** - The [CMake Tools Variant](https://vector-of-bool.github.io/docs/vscode-cmake-tools/variants.html) currently selected.  Controls what configuration options are passed to CMake. Click to choose other options. The template defines two variants by default: 
    - **Release** - the binaries are optimized for size and speed
    - **Debug** - the binaries are not optimized and include embedded Debugging information
- **Kit** - The [CMake Tools Kit](https://vector-of-bool.github.io/docs/vscode-cmake-tools/kits.html) currently selected. Controls which compiler or toolchain CMake is told to generate files for. Click to choose other options. The one you will likely use is **Visual Studio Community 2019 Release - amd64** which is the 64-bit MSVC compiler. This compiler is available in the MAHI Lab Box. Place this folder ("Microsoft Visual Studio") in your "Program Files (x86)" folder. If you already have a "Microsoft Visual Studio" folder, simply add the "2019" folder to that folder. Once you have done this, next time you scan for kits/select a kit with CMake in Visual Studio Code the Visual Studio Build Tools 2019 Release 64 bit compiler should be available.
- **Build** - Builds a selected target ([all] by default, but could be a single library/executable if your project defines multiple targets)
- **Debug** - Debugs a selected target displaying pertinent info in the Debug sidebar on the left (Bug Icon). You'll want to have the Debug Variant selected when debugging.

The template Variants and Kits are can be defined in two files in the `.vscode` folder: `cmake-kits.json` and `cmake-variants.yaml`. It is not required to use these files, but feel free to expand the Variants as your CMake project options grow.

You're now ready to start developing mahi-lib based apps! From VS Code you have everything at your fingertips, and should no longer have to execute CMake commands from the terminal. Finally note that a handful of useful CMake Tools commands can be accessed via the command palette with Ctrl+Shift+P and by typing "cmake".

### Next: [[Building mahi-util|Building mahi-util]]