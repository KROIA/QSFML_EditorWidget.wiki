<!-- omit in toc -->
# ImGui integration

> <img src="Images/Icons/ui-design.png" alt="TitleImage"  width="100" style="vertical-align:middle;"> 

---

---

> <a href="https://github.com/ocornut/imgui"><img src="Images/Icons/external-link.png" alt="Logger Library Repository" style="vertical-align:middle;" width="40"></a> Visit the [ImGui library](https://github.com/ocornut/imgui) to learn it in detail.

## Setup
Add the **ImGuiSFML.cmake** dependency to the dependncy folder. You can find the file [here](https://github.com/KROIA/QT_cmake_library_template/tree/dependencies/dependencies).<br>
Reconfigure the CMake Project.<br>
ImGui for SFML should be available now.
``` C++
#if IMGUI_SFML_LIBRARY_AVAILABLE == 1
    // ImGui for SFML is available
#else
    // ImGui is not available
#endif
```

## How to use it?
>:bulb:<br>
ImGui drawing only wokrs for the main camera window, this means if multiple cameras are in a scene, only the main camera will show the ImGui windows.<br>
Each Scene creates its own ImGui context.

