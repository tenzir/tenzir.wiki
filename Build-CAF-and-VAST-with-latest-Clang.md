# macOS

- Install the latest version of Clang, e.g., via `brew install llvm`.
- Make sure to build CAF with C++17: 
  ```
  CXX=/usr/local/opt/llvm/bin/clang++ LDFLAGS=$(/usr/local/opt/llvm/bin/clang-format --ldflags) ./configure --
  language=c++17
  ```
- Build VAST with the same compiler:
  ```
  CXX=/usr/local/opt/llvm/bin/clang++ LDFLAGS=$(/usr/local/opt/llvm/bin/clang-format --ldflags) ./configure
  ```
