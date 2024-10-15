<!-- omit in toc -->
# QSFML EditorWidget
- [About](#about)
- [Features](#features)
- [Installation](#installation)
    - [Dependencies](#dependencies)
- [How to use](#how-to-use)
    - [Learn more about the most important classes:](#learn-more-about-the-most-important-classes)




## About

> <a href="https://github.com/KROIA/QT_cmake_library_template"><img src="Images/Icons/bookshelf.png" alt="Library Template Repository" style="vertical-align:middle;" width="40"></a> This library was created using the [library template](https://github.com/KROIA/QT_cmake_library_template)


This library is used to create simulations or simple games. It doesn't have all the advanced features that a modern game engine supports, but it is designed to be simple and easy. The idea behind this project is to have a tool that can be used to create simulation environments for AI-based or physics simulations.

<table>
<tr>
<td>
<div align="center">
    <img src="Images/Gravity.gif" > 
</div>
</td>
<td>
<div align="center">
    <img src="Images/Lightsim.gif" > 
</div>
</td>
</tr>
<tr>
<td>
<div align="center">
    <img src="Images/Pendulum.gif" > 
</div>
</td>
<td>
<div align="center">
    <img src="Images/CollisionExample.gif" > 
</div>
</td>
</tr>
</table>

## Features
* Easy integration into a QT widget
* GameObjects organized in a tree structure
* Multi-threaded GameObject updates for complex scenes (if enabled)
* GameObjects can be customized without creating an inherited class
* Components allow you to add special functionality to a GameObject.
* Collision detection for polygon shapes using Collider component.
* Multiple camera views can be used in one scene.
* Predefined Components ready to use.
* Disable specific parts of the update loop for all or individual objects to speed up the engine


## Installation
#### Dependencies

* <a href="https://github.com/yse/easy_profiler"><img src="Images/Icons/arrows.png" alt="Easy Profiler"  width="40" style="vertical-align:middle;"></a> [easy_profiler](https://github.com/yse/easy_profiler) to enable performace profiling<br>
* <a href="https://github.com/KROIA/Logger"><img src="Images/Icons/chat.png" alt="Logger"  width="40" style="vertical-align:middle;"> [Logger](https://github.com/KROIA/Logger)</a> to create log messages to the console<br>
* <a href="https://github.com/SFML/SFML"><img src="Images/Icons/sfml-icon-small.png" alt="SFML"  width="40" style="vertical-align:middle;"></a> [SFML](https://github.com/SFML/SFML) as graphics library<br>
* <a href="https://www.qt.io/download-dev"><img src="Images/Icons/QT.png" alt="QT Framework"  width="40" style="vertical-align:middle;"></a> [Qt Framework](https://www.qt.io/download-dev) and [Qt VisualStudio Tools](https://marketplace.visualstudio.com/items?itemName=TheQtCompany.QtVisualStudioTools2022)<br>

Download this repository and open the root CMakeLists.txt Project with Visual Studio.<br>
After CMake has configured the Project, press **build->install**.<br>
This will build all targets and copies the nessesarry QT dll's to the build directory. 

## How to use
#### Learn more about the most important classes:

<a href="">

> <a href="https://github.com/KROIA/QSFML_EditorWidget/wiki/Scene"><img src="Images/Icons/gears.png" alt="Scene"  width="30" style="vertical-align:middle;"></a> **[Scene](https://github.com/KROIA/QSFML_EditorWidget/wiki/Scene)**<br>

> <a href="https://github.com/KROIA/QSFML_EditorWidget/wiki/GameObject"><img src="Images/Icons/car.png" alt="GameObject"  width="30" style="vertical-align:middle;"></a> **[GameObject](https://github.com/KROIA/QSFML_EditorWidget/wiki/GameObject)**<br>

> <a href="https://github.com/KROIA/QSFML_EditorWidget/wiki/Component"><img src="Images/Icons/Components.png" alt="Components"  width="30" style="vertical-align:middle;"></a> **[Component](https://github.com/KROIA/QSFML_EditorWidget/wiki/Component)**<br>

> <a href="https://github.com/KROIA/QSFML_EditorWidget/wiki/Logging"><img src="Images/Icons/chat.png" alt="Logger"  width="30" style="vertical-align:middle;"></a> **[Logging to console](https://github.com/KROIA/QSFML_EditorWidget/wiki/Logging)**<br>

> <a href="https://github.com/KROIA/QSFML_EditorWidget/wiki/Profiling"><img src="Images/Icons/arrows.png" alt="Profiler"  width="30" style="vertical-align:middle;"></a> **[Profiling the application](https://github.com/KROIA/QSFML_EditorWidget/wiki/Profiling)**<br>





