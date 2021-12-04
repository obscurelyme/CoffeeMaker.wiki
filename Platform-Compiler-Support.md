The goal of CoffeeMaker is to be cross platform compatible. As such it is fully capable of compiling on Linux, OSX, and Windows systems. Prior to the coroutine patch virtually any compiler could be used on any of the 3 systems. Since the coroutine patch things have become a bit more limiting as there are a bunch of additional factors to get coroutine support using Clang, which only has partial coroutine support. The final list of workstations I have worked with and have gotten successful compiles. 

Windows: MSVC, GCC \
OSX: Clang, Apple Clang, GCC \
Linux: GCC

Theoretically it's just a few simple compiler options to get Clang to work everywhere but I have yet to figure this part out. `-std=c++2a -stdlib=libc++` or even `-std=gnu++20 -stdlib=libc++` have not worked as compiler options in addition to the most likely still required `-fcoroutine-ts`. 
