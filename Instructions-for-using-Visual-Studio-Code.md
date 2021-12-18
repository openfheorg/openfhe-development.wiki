Instructions for using vscode
=============================

**Table of Contents**
- [General Configuration](#general-configuration)
  - [Decrease Memory & CPU usage](#decrease-memory--cpu-usage)
  - [Setup Palisade Install Path](#setup-palisade-install-path)
  - [Markdown](#markdown)
  - [Setup Code Formatting](#setup-code-formatting)
  - [Setup code for Git](#setup-code-for-git)
- [Setup Debugger](#setup-debugger)
  - [Multiple Targets](#multiple-targets)
  - [Build and Debug](#build-and-debug)

General Configuration
=====================

This section includes setting snippets to include in the to work with Palisade in a friendly manor. In addition we have some recommended extensions for developers to use:

- [Clang-Format]
- [GitLens]
- [C/C++]
- [Markdown All in One]

Decrease Memory & CPU usage
---------------------------

Code uses inotify to monitor file changes, use the following to tell Code to ignore the build outputs.

```
// Ignore build directory, saves a lot of memory and CPU!
"files.watcherExclude": {
    "**/build/**": true
},
```

Setup Palisade Install Path
---------------------------

If developing external to the Palisade repository the following are great to add to the local `.vscode/settings.json`. This is normally intended for users or working with independent example repositories. 

```json
// Include installed palisade for library references
"C_Cpp.default.includePath": [
    "/usr/local/include/palisade/core",
    "/usr/local/include/palisade/pke",
    "/usr/local/include/palisade/cereal",
    // "/usr/local/include/palisade/binfhe", // (optional) only needed if working with circuits
],
```

> :warning: Using this inside the Palisade Development repository will create duplicate references, don't use it inside the repo.

Markdown
--------

Palisade uses markdown documents inside the repository to document details about the code. To get the most from code use the extension [Markdown All in One].

Setup Code Formatting
---------------------

Install the [Clang-Format] Extensions

There are `.clang-format` files in the repository, the following setting will enable the formatter and point it to the configuration files.

```json
// Code Formatting
"[cpp]": {
    "editor.defaultFormatter": "xaver.clang-format"
},
"clang-format.language.cpp.enable": true,
"clang-format.assumeFilename": ".clang-format",
```

Setup code for Git
------------------

You can use code for git diffs, merges, and rebasing (rebasing works best with the [GitLens] extension installed)

```config
[core]
	editor = code --wait
[diff]
	tool = vscode
[difftool "vscode"]
	cmd = code --wait --diff $LOCAL $REMOTE
[merge]
	tool = vscode
[mergetool "vscode"]
	cmd = code --wait $MERGED
```

Setup Debugger
==============

To set up the debugger for examples that uses palisade, the examples need to be compiled with cmake with the debug mode ON. This is done by using the command: 

```bash
cmake -DCMAKE_BUILD_TYPE=Debug ..
```

Then, add configuration to launch.json file in vscode. This file is created in the .vscode folder of the project by using the menu option Run -> Add Configuration. Then choose 'C/C++ (gdb) Launch' from the dropdown. The option '(gdb) Attach' allows to attach the debugger to an already running process. More on the other options are available in the [vscode tutorial](https://code.visualstudio.com/docs/editor/debugging).

A sample configuration looks as below for a target 'example':

```json
{
    "version": "0.2.0",
    "configurations": [
        
        {
            "name": "Server",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/bin/example",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        },
    ]
```

The main arguments in the configuration are "name", "type", "request", "program" and "args". The "args" 
argument is to pass arguments to the target example (such as port number if the example is a server application). After saving the file with this configuration, the debug options that are available with vscode can be accessed (from the Run menu and Debug view) for the example. 

Multiple Targets
----------------

In case of examples with multiple targets (such as a client and server), we can add multiple configurations for the targets in the same launch.json file. A sample configuration looks as below for targets 'client' and 'server':

```json
{
    "version": "0.2.0",
    "configurations": [
        

        {
            "name": "Server",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/bin/server",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        },

        {
            "name": "Client",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/bin/client",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
        
    ]

}
```

After saving this file with the configuration for the multiple targets, the debug view (from the side bar) can be used to choose the target (from a dropdown list of the configuration "names") that we want to debug and we can run multiple debuggers for different targets.


Build and Debug
---------------

To enable rebuilding with cmake options before debugging use the `task.json`. This file is stored in `.vscode` directory.

`task.json`
```json
        {
            "label": "buildCmake",
            "type": "shell",
            "command": "cd build && rm CMakeCache.txt && cmake .. -DCMAKE_BUILD_TYPE=Debug && make"
        },
```

and add it to your launch options in `launch.json`

`launch.json`
```json
            "preLaunchTask": "buildCmake32",
```

> **Note** - this goes at the same level as `name`, `type`, etc.


<!-- References -->
[GitLens]: https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens
[Clang-Format]: https://marketplace.visualstudio.com/items?itemName=xaver.clang-format
[C/C++]: https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools
[Markdown All in One]: https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one