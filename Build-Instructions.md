### Prerequisites

***

Building the gtest-runner from source requires having the following programs installed

* A working compiler
  * Windows:
    * _Recommended_: [Visual Studio 2015](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx). 
    * _Minimum_: Visual Studio 2013 is the minimum compatible compiler.
  * Linux:
    * _Minimum_: gcc 4.9.3.
* Qt
  * _Recommended_: [Qt 5.6](http://www.qt.io/download/) in order to support high-DPI monitors.
  * _Minimum_: Qt 5.3 for non high-DPI monitors.
* CMake
  * _Recommended_: [CMake 3.5.1](https://cmake.org/download/)
  * _Minimum_: CMake 3.0

### Windows Build

***

1. Unzip the source files.
  * example: extract the files to `C:\workspace\gtest-runner`
2. Open a command line terminal by typing `cmd` into the cortana/start menu bar.
3. use `cd` to navigate to the root directory of the source code.
  * example: `cd C:\workspace\gtest-runner`
4. Ensure that the `QTDIR` environment variable is properly set by typing `echo %QTDIR%`. You should see something like

  > C:\Qt\5.6\msvc2015

  where msvc2015 is the name of your compiler. If you are building for x64, it should be in the form msvc2015_64.
5. 


