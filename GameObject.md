<!-- omit in toc -->
# GameObject

- [Hirarchy](#hirarchy)
- [Predefined GameObjects](#predefined-gameobjects)
- [Create custom GameObjects](#create-custom-gameobjects)


## Hirarchy

<picture>
    <source align="center" media="(prefers-color-scheme: dark)" srcset="Images/ObjectHirarchyDM.png" width="400">
    <img align="center" alt="a" src="Images/ObjectHirarchyLM.png" width="400">
</picture><br>

A **GameObject** is the base class for any object that gets added to the Scene.
GameObjects can contain multiple [Components](Component.md) and child GameObjects.
A GameObject will have a `Transform` Component by default when it gets instantiated. The Transform Component is needed to be able to move, rotate and scale a GameObject.


## Predefined GameObjects
* BackgroundGrid
* CameraController
* CameraWindow
* DefaultEditor
* LineChart
* RuntimeInfo
* VisibleCamera

## Create custom GameObjects
