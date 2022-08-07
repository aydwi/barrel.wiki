Barrel ultimately is a tool which invokes `brew` commands in a shell. In doing so, it tries to make sure that its own overhead is negligible. I ran a few benchmarks using [hyperfine](https://github.com/sharkdp/hyperfine) on a Macbook Air (2020), M1 with target architecture `x86_64`, and the results indicate that using Homebrew via Barrel is virtually indistinguishable from using Homebrew directly. Networked and disk I/O intensive `brew` commands are not used for benchmarking due to their inherent unpredictability during execution.

## Configuration used:

**Homebrew:**

```
macOS: 12.5-x86_64
HOMEBREW_VERSION: 3.5.8
HEAD: ff9c2500195cc357d4a06f99d462f8d8a5d37892
Homebrew Ruby: 2.6.8
CPU: octa-core 64-bit westmere
```

**Homebrew via Barrel (Ext):**

```
macOS: 12.5-x86_64
Compiler: Apple clang version 13.1.6 (clang-1316.0.21.2.5)
Target: x86_64-apple-darwin21.6.0
Build command: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++  -isystem /Users/aydwi/Projects/barrel/install/include -O3 -DNDEBUG -arch x86_64 -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX12.3.sdk -std=gnu++20 -o CMakeFiles/Ext.dir/main.cpp.o -c /Users/aydwi/Projects/ext/main.cpp"
```


## Benchmark #1

Executing the command `brew config` 100 times.


<img width="841" alt="Homebrew" src="https://user-images.githubusercontent.com/29029116/183273970-38d1462a-4ae7-4b3d-a982-6e79b08691a7.png">

_Homebrew_ ↑

<img width="841" alt="Barrel" src="https://user-images.githubusercontent.com/29029116/183273972-1fdc055b-495c-4ecd-bdd1-b92a019d50df.png">

_[Homebrew via Barrel](https://gist.github.com/aydwi/ed63705f7fadf9f5a4a307372f560f48#file-main-cpp)_ ↑


## Benchmark #2

Executing the command `brew list` 100 times.


<img width="841" alt="Screen Shot 2022-08-07 at 09 51 30" src="https://user-images.githubusercontent.com/29029116/183275245-7e7920d2-ab94-4601-9fdf-e6bead044ac0.png">

_Homebrew_ ↑

<img width="841" alt="Screen Shot 2022-08-07 at 10 06 59" src="https://user-images.githubusercontent.com/29029116/183275489-d6739a28-5068-4953-af1e-2e127aa00e45.png">

_[Homebrew via Barrel](https://gist.github.com/aydwi/f4d69d9cfedee14d058d8d32a72da9a7#file-main-cpp)_ ↑
