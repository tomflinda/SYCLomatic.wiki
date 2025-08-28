Step 1: Create a folder named syclomatic_home, then clone SYCLomatic and create new folders named c2s_install (to put the output executable files) and build (to put the build progress files) in it. The file tree maybe like this:

```
syclomatic_home
|-- build
|-- c2s_install
|-- SYCLomatic
```

Step 2: Build project:
```
cd build
cmake -G Ninja  -DLOCAL_LIT_TEST=ON -DLLVM_BUILD_EXAMPLES=ON -DLLVM_BUILD_EXAMPLES=ON -DLLVM_ENABLE_TERMINFO=Off -DCMAKE_EXPORT_COMPILE_COMMANDS=ON  -DCMAKE_INSTALL_PREFIX=../c2s_install -DLLVM_ENABLE_PROJECTS="clang" -DCMAKE_BUILD_TYPE=Release  -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_TARGETS_TO_BUILD="X86;NVPTX" ../SYCLomatic/llvm
ninja -j80 install-dpct  # install c2s
ninja -j80 check-clang-dpct # run lit test

```
Step 3: Debug c2s (assume cuda file is in “test” folder):

```
gdb build/bin/c2s

(gdb) set args --out-root=test test/test.cu
(gdb) r
```

Usually, a bash script is used to run the config, build, and run the lit test process, shown as follows:
```
~/Repo/build_release$ cat ../run_build_SYCLomatic_release.sh
cmake -G Ninja  -DLOCAL_LIT_TEST=ON -DLLVM_BUILD_EXAMPLES=ON -DLLVM_BUILD_EXAMPLES=ON -DLLVM_ENABLE_TERMINFO=Off -DCMAKE_EXPORT_COMPILE_COMMANDS=ON  -DCMAKE_INSTALL_PREFIX=/mnt/hdd/Chenwei/Repo/SYCLomatic_install_release -DLLVM_ENABLE_PROJECTS="clang" -DCMAKE_BUILD_TYPE=Release  -DLLVM_ENABLE_ASSERTIONS=ON -DLLVM_TARGETS_TO_BUILD="X86;NVPTX" /path/to/SYCLomatic/llvm
ninja -j80 install-dpct
ninja -j80 check-clang-dpct

#sh ~/hdd/Repo/dpd_icl-syclct/clang/tools/dpct/run_dpct_lit_test.sh

#-DCMAKE_BUILD_TYPE=RelWithDebInfo
#-DCMAKE_BUILD_TYPE=Debug

#export PATH=/mnt/hdd/Chenwei/Repo/SYCLomatic_install_release/bin:$PATH
#export CPATH=/mnt/hdd/Chenwei/Repo/SYCLomatic_install_release/include:$CPATH
~/Repo/build_release$ CUDA_PATH=/path/to/cuda-12.x   bash ../run_build_SYCLomatic_release.sh

```
Run lit test seperately, shown as:
```
$ CUDA_PATH=~/lin/cuda-12.8 ./bin/llvm-lit -a -v ~/Repo/SYCLomatic/clang/test/dpct/asm/ld.cu
```

