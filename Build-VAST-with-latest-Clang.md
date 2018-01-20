# macOS

- Install the latest version of Clang, e.g., via `brew install llvm`.
- Build VAST with the HomeBrew Clang compiler:
  ```
  CXX=/usr/local/opt/llvm/bin/clang++ LDFLAGS=$(/usr/local/opt/llvm/bin/llvm-config --ldflags) ./configure
  ```
