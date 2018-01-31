# macOS

- Install the latest version of Clang, e.g., via `brew install llvm`.
- Build VAST with the HomeBrew Clang compiler:
  ```
  CXX=/usr/local/opt/llvm/bin/clang++ LDFLAGS=$(/usr/local/opt/llvm/bin/llvm-config --ldflags) ./configure
  ```

# Linux
- Build llvm and clang
```
#!/bin/bash

CLANG_HOME=/opt/src/clang # clang build dir
VERSION=tags/RELEASE_501/final  # version to use, default was trunk

cd $CLANG_HOME
svn co http://llvm.org/svn/llvm-project/llvm/$VERSION llvm

cd $CLANG_HOME/llvm/tools
svn co http://llvm.org/svn/llvm-project/cfe/$VERSION clang

cd $CLANG_HOME/llvm/tools/clang/tools
svn co http://llvm.org/svn/llvm-project/clang-tools-extra/$VERSION extra

cd $CLANG_HOME/llvm/tools
svn co http://llvm.org/svn/llvm-project/lld/$VERSION lld
svn co http://llvm.org/svn/llvm-project/polly/$VERSION polly

cd $CLANG_HOME/llvm/projects
svn co http://llvm.org/svn/llvm-project/compiler-rt/$VERSION compiler-rt
svn co http://llvm.org/svn/llvm-project/libcxx/$VERSION libcxx
svn co http://llvm.org/svn/llvm-project/libcxxabi/$VERSION libcxxabi
svn co http://llvm.org/svn/llvm-project/test-suite/$VERSION test-suite

cd $CLANG_HOME
mkdir build
cd build
cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release ../llvm
make -j 24
make install
```
- Build VAST with that clang compiler installed to `/usr/local/` (note the extra argument `-lc++abi` to LDFLAGS):
  ```
  CXX=/usr/local/bin/clang++ LDFLAGS="$(/usr/local/bin/llvm-config --ldflags) -lc++abi" ./configure
  ```
- Remember to build CAF in the same way, otherwise linking VAST fails for me