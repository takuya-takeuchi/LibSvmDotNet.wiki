# Requirements
* [LIBSVM](https://github.com/cjlin1/libsvm/)
  * 3.22
* Compiler
  * [GCC](https://gcc.gnu.org/)
    * 7 or higher
  * [Clang](https://clang.llvm.org/)
    * 4 or higher
* [.NET Core 2.0](https://www.microsoft.com/net/core)

# How to build LIBSVM
1. Change to libsvm directory
1. Type the following code in a console:
```
gcc -shared -fPIC svm.cpp -o libsvm.so
```
Or
```
g++ -shared -fPIC svm.cpp -o libsvm.so
```
Or
```
clang -shared -fPIC svm.cpp -o libsvm.so
```
After this, ***libsvm.so*** will be generated in libsvm.

# How to build LibSvmDotNet by Command Line
## Preparations
1. Install .NET Core 2.0 by following the [official page](https://www.microsoft.com/net/core)
## Build
1. Open **LibSvmDotNet\src\LibSvmDotNet** in console
1. Type the following code in a console:
```
dotnet restore
dotnet msbuild /p:DefineConstants=LINUX /p:Configuration=Release
```
Or
```
dotnet restore
dotnet msbuild /p:DefineConstants=LINUX /p:Configuration=Debug
```