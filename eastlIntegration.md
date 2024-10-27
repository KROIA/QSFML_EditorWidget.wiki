<!-- omit in toc -->
# ImGui integration

> <img src="Images/Icons/ea.png" alt="TitleImage"  width="100" style="vertical-align:middle;"> 

---

> <a href="https://github.com/electronicarts/EASTL"><img src="Images/Icons/external-link.png" alt="EA STL Repository" style="vertical-align:middle;" width="40"></a> Visit the [EA STL](https://github.com/electronicarts/EASTL) to learn it in detail.

## Setup
Add the **EASTL.cmake** dependency to the dependncy folder. You can find the file [here](https://github.com/KROIA/QT_cmake_library_template/tree/dependencies/dependencies).<br>
Reconfigure the CMake Project.<br>
EA STL for SFML should be available now.
``` C++
#if EASTL_LIBRARY_AVAILABLE == 1
    // ImGui for SFML is available
#else
    // ImGui is not available
#endif
```

## How to use it?
To be compatible to the default C++ STL, the namespace QSFML implements **using** for aliasing the EA STL and c++ STL containers.<br>
Checkout the file `QSFML_EditorWidget_base.h` to see all used containes.<br>
``` C++
// Default c++ code
std::vector<int> myInts;
myInts.push_back(10);
// do something...
```
This code can be replaced by:
``` C++
// Default c++ code
QSFML::vector<int> myInts;
myInts.push_back(10);
// do something...
```
If the dependency EASTL.cmake is not available, then `QSFML::vector<>` is equal to `std::vector<>`. <br>
If the dependency EASTL.cmake is available, then `QSFML::vector<>` is equal to `eastl::vector<>`.

By using the EA Templates via the QSFML namespace, it does not matter if the dependency is available or not, if it is not available, the default c++ STL is used...
