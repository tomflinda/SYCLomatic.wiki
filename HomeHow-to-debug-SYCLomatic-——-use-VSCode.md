Welcome to the SYCLomatic wiki!

# Step 1: Download some necessary extensions.
* .NET Install Tool for Extension Authors
* CMake Language Support
* clangd
* CodeLLDB

# Step2: Add “launch.json” and “tasks.json” in “.vscode” folder, create new folders named “vscode-build” (to put the build progress files).

```
syclomatic_home
|-- .vscode
   |-- launch.json
   |-- tasks.json
|-- vscode-build
|-- SYCLomatic

```
launch.json:

```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "dpct",
            "type": "lldb",
            "request": "launch",
            "program": "${workspaceFolder}/vscode-build/bin/dpct",
            "args": [
                "--out-root=${workspaceFolder}/test/out",
                "--no-incremental-migration",
                "${workspaceFolder}/test/test.cu",
                "--format-range=none"
            ],
            "preLaunchTask": "install-dpct"
        },
        {
            "name": "dpct-pkg",
            "type": "lldb",
            "request": "launch",
            "program": "${workspaceFolder}/vscode-build/bin/dpct",
            "args": [
                "--in-root=${workspaceFolder}/pkg_test",
                "--out-root=${workspaceFolder}/pkg_test_out",
                "--no-incremental-migration",
                "--process-all",
                "--format-range=none",
                "--use-pure-sycl"
            ],
            "cwd": "${workspaceFolder}",
            "preLaunchTask": "install-dpct",
        },
        {
            "name": "clang-ast",
            "type": "lldb",
            "request": "launch",
            "program": "${workspaceFolder}/vscode-build/bin/clang",
            "args": [
                "-Xclang",
                "-ast-dump",
                "-fsyntax-only",
                "${workspaceFolder}/test/test.cpp",
                "-nocudalib"
            ],
            "cwd": "${workspaceFolder}",
            "preLaunchTask": "install-clang",
        }
    ]
}
```
tasks.json:

```
{
    "tasks": [
        {
            "type": "shell",
            "label": "cmake",
            "command": "cmake",
            "args": [
                "-G",
                "Ninja",
                "-DCMAKE_INSTALL_PREFIX=${workspaceFolder}/vscode-build/c2s_install",
                "-DCMAKE_BUILD_TYPE=Debug",
                "-DLLVM_ENABLE_PROJECTS=\"clang\"",
                "-DLLVM_TARGETS_TO_BUILD=\"X86;NVPTX\"",
                "${workspaceFolder}/SYCLomatic/llvm/"
            ],
            "options": {
                "cwd": "${workspaceFolder}/vscode-build"
            }
        },
        {
            "label": "install-dpct",
            "command": "ninja",
            "args": [
                "-j",
                "16",
                "install-dpct"
            ],
            "options": {
                "cwd": "${workspaceFolder}/vscode-build"
            },
            "dependsOn": [
                "cmake"
            ]
        },
        {
            "label": "install-clang",
            "command": "ninja",
            "args": [
                "-j",
                "16",
                "install-clang"
            ],
            "options": {
                "cwd": "${workspaceFolder}/vscode-build"
            },
            "dependsOn": [
                "cmake"
            ]
        }
    ],
    "version": "2.0.0"
}
```
c_cpp_properties.json:

```
{
    "configurations": [
        {
            "name": "Linux",
            "includePath": [
                "${workspaceFolder}/**"
            ],
            "defines": [],
            "compilerPath": "/usr/bin/gcc",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "linux-gcc-x64",
            "compileCommands": "/mnt/hdd/Chenwei/Repo/.vscode/compile_commands.json",
            "configurationProvider": "ms-vscode.cmake-tools"
        }
    ],
    "version": 4
}
```

Step 3: Chose "dpct" and click the green "start" button to start debug. Set the "clangd" when need auto complete:
Clangd: Arguments
```
--compile-commands-dir=${workspaceFolder}/vscode-build
```
Clangd: Fallback Flags

```
-std=c++17
--cuda-path=/path-to-cuda/ (make sure has a version.txt file)
--cuda-gpu-arch=sm_70
```

比如settings.json:
```
{
    // 禁用微软 C/C++ 扩展的功能（避免与 clangd 冲突）
    "C_Cpp.intelliSenseEngine": "disabled",
    "C_Cpp.autocomplete": "disabled",
    "C_Cpp.errorSquiggles": "disabled",
  
    // 配置 clangd
    "clangd.path": "clangd",  // 自动检测路径，若失败则指定绝对路径（如 "/usr/bin/clangd"）
    "clangd.arguments": [
      "--compile-commands-dir=${workspaceFolder}/",  // 指向编译数据库目录
      "--background-index", // 后台索引加速补全
      "--clang-tidy",  // 启用静态检查
      "--header-insertion=never",  // 禁止自动插入头文件
      "--completion-style=detailed",  // 详细补全提示
      "--query-driver=/export/users/chenweis/clovis_workspace/xmain-clovis/builds/xmainefi2linux_prod/llvm/bin/clang++"  // 使用编译的clang指定编译器路径（帮助解析系统头文件）
    ]
  }

```


Refer to:

https://github.com/tangjj11/SYCLomatic/wiki/How-to-debug-SYCLomatic-%E2%80%94%E2%80%94-use-VSCode
