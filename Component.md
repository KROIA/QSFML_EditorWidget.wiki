<!-- omit in toc -->
# Component

> <img src="Images/Icons/Components.png" alt="TitleImage"  width="100" style="vertical-align:middle;"> 

---

- [Predefined Components](#predefined-components)
- [Create new Components](#create-new-components)
  - [Drawable](#drawable)
  - [SfEventHandle](#sfeventhandle)
  - [AbstractPressEvent](#abstractpressevent)
  - [Updatable Component](#updatable-component)
- [Instantiating Components](#instantiating-components)
- [Deleting Components](#deleting-components)
- [Interface to the parent GameObject](#interface-to-the-parent-gameobject)
- [Logging to console](#logging-to-console)

---

Components are used to bring live to an GameObject. You can define your own Components.

## Predefined Components
* Drawables
  * Image
  * LinePainter
  * PathPainter
  * PixelPainter
  * PointPainter
  * RectPainter
  * Shape
  * Text
  * VectorFieldPainter
  * VectorPainter
* Physics Components
  * Collider
* Button
* KeyPressEvent
* MouseFollower
* MousePressEvent
* Transform

---
## Create new Components
Depending on what your Component should do, you can inherit one of the following Components:
* `Drawable`
* `SfEventHandle`
* `AbstractPressEvent`
* `QSFML::Utilities::Updatable` (Is not a Component, but can be used in a Component)

> :warning: **Component declaration macro**<br>
> Always make sure you add the **`COMPONENT_DECL`** and **`COMPONENT_IMP`** macros in your derived Component. <br>
> It is used to create the **`clone()`** function which is used when you clone Objects or Components

### Drawable
Drawing stuff to the screen is essential in a game/simulation. Use the Drawable Component as a base class to create a custom painter.<br>
Reimplement the `drawComponent` function to draw your stuff.<br>
The `state` parameter already contains the transformed transform for this Component.<br>
This enables a drawable Component to draw relative to its parent GameObject.<br>
For exampe, if you rotate the GameObject, the painters transform also gets rotated.<br>
If you don't want to draw relative to the parent. Just reset the transform:
``` C++
states.transform = sf::Transform::Identity;
```
<table>
<tr>
<td> LinePainter.cpp </td> <td> LinePainter.h </td>
</tr>
<tr>
<td>

```c++
COMPONENT_IMPL(LinePainter)
LinePainter::LinePainter(const std::string &name)
    : Drawable(name)
{

}
LinePainter::LinePainter(const LinePainter &other)
    : Drawable(other)
{

}
.
.
.
void LinePainter::drawComponent(sf::RenderTarget& target,
                                sf::RenderStates states) const
{ 
    for (auto& line : m_lines)
    {
        sf::Vertex m_relativeVertices[4];
        sf::Vector2f direction = line.end - line.start;
        float dist =  sqrt(direction.x*direction.x+direction.y*direction.y);
        if(dist == 0)
            continue;   
        sf::Vector2f unitDirection = direction / dist;
        sf::Vector2f unitPerpendicular(-unitDirection.y,unitDirection.x);

        sf::Vector2f offset = (line.thickness/2.f)*unitPerpendicular;

        m_relativeVertices[0].position = line.start + offset;
        m_relativeVertices[1].position = line.end + offset;
        m_relativeVertices[2].position = line.end - offset;
        m_relativeVertices[3].position = line.start - offset;
        for (int i=0; i<4; ++i)
            m_relativeVertices[i].color = line.color;
        target.draw(m_relativeVertices,4,sf::Quads, states);
    }
}

```

</td>
<td>
    
```c++

#pragma once

#include "QSFML_EditorWidget_base.h"
#include "Components/base/Drawable.h"

namespace QSFML
{
namespace Components
{
class QSFML_EDITOR_WIDGET_EXPORT LinePainter : public Drawable
{
    public:
        LinePainter(const std::string &name = "LinePainter");
        LinePainter(const LinePainter &other);
        COMPONENT_DECL(LinePainter);
       
        .
        .
        .

    private:
        void drawComponent(sf::RenderTarget& target,
            sf::RenderStates states) const override;
        ...
};
}
}












```
</td>
</tr>
</table>

To speed up a painter you can use OpenGL directly to draw your stuff.
``` C++
void LinePainter::drawComponent(sf::RenderTarget& target,
                                sf::RenderStates states) const
{ 
    // Always load a transform first because SFML does not reset the transform after drawing shapse
    glLoadMatrixf(states.transform.getMatrix());

    // Iterate through the lines and draw each one using OpenGL
    for (auto& line : m_lines)
    {
        // Set the color for the line
        const sf::Color& color = line.color;

        // Draw the quad using OpenGL immediate mode
        glBegin(GL_QUADS);
        glColor4ub(color.r, color.g, color.b, color.a); // Set color with RGBA
        glVertex2f(line.points[0].x, line.points[0].y);
        glVertex2f(line.points[1].x, line.points[1].y);
        glVertex2f(line.points[2].x, line.points[2].y);
        glVertex2f(line.points[3].x, line.points[3].y);
        glEnd();
    }
}
```

### SfEventHandle
If your Component should catch sf::Events, use this base class to derive from.<br>
Here is an example of a `MouseFollower` Component that inherits from the SfEventHandle
<table>
<tr>
<td> MouseFollower.cpp </td> <td> MouseFollower.h </td>
</tr>
<tr>
<td>

```c++
#include "Components/MouseFollower.h"
#include "objects/base/GameObject.h"
#include "objects/CameraWindow.h"

namespace QSFML
{
namespace Components
{
COMPONENT_IMPL(MouseFollower)
MouseFollower::MouseFollower(const std::string &name)
    : QObject()
    , SfEventHandle(name)
{

}
MouseFollower::MouseFollower(const MouseFollower &other)
    : QObject()
    , SfEventHandle(other)
{

}

void MouseFollower::sfEvent(const std::pair<Objects::CameraWindow*, std::vector<sf::Event>>& events)
{
    Objects::CameraWindow* cam = events.first;
    for (auto& event : events.second)
    {
        switch (event.type)
        {
            case sf::Event::MouseMoved:
            {
                sf::Vector2f worldPos = cam->getThisCameraMouseWorldPosition();
                sf::Vector2i pixelPos = cam->getThisCameraMousePosition();
    
                emit mousePosChanged(worldPos, pixelPos);
                return;
            }
            default:
                break;
        }
    }
}
}
}

```

</td>
<td>
    
```c++
#pragma once

#include "QSFML_EditorWidget_base.h"
#include "Components/base/SfEventHandle.h"

#include <QObject>

namespace QSFML
{
namespace Components
{
/**
 * @class MouseFollower
 * @brief The MouseFollower is a Component that will emit a signal when the mouse moves
 */
class QSFML_EDITOR_WIDGET_EXPORT MouseFollower : public QObject, public SfEventHandle
{
        Q_OBJECT
    public:
    MouseFollower(const std::string &name = "MouseFollower");
    MouseFollower(const MouseFollower &other);
    COMPONENT_DECL(MouseFollower);

    /**
     * @brief 
     * Gets called by the Scene to process the events for a specific camera.
     * @param events 
     */
    void sfEvent(const std::pair<Objects::CameraWindow*, std::vector<sf::Event>> &events) override;


    signals:

    /**
     * @brief
     * This signal is emitted when the mouse position changes
     * @param worldPos
     * @param pixelPos
     */
    void mousePosChanged(const sf::Vector2f &worldPos,
                         const sf::Vector2i &pixelPos);
};
}
}

```
</td>
</tr>
</table>




### AbstractPressEvent
The AbstractPressEvent Component can emit fallingEdge, down, risingEdge signals. This can be used to trigger for Key inputs, or custom buttons inside your Scene.
Just reimplement the `getCurrentValue()` function and check if it is pressed or not.
Edge detection will be done in the base class. 

<table>
<tr>
<td> KeyPressEvent.cpp </td> <td> KeyPressEvent.h </td>
</tr>
<tr>
<td>

```c++
#include "Components/KeyPressEvent.h"

namespace QSFML
{
namespace Components
{
COMPONENT_IMPL(KeyPressEvent)
KeyPressEvent::KeyPressEvent(const std::string &name,
                             sf::Keyboard::Key key)
    : AbstractPressEvent(name)
    , m_key(key)
{
 
}
KeyPressEvent::KeyPressEvent(const KeyPressEvent &other)
    : AbstractPressEvent(other)
    , m_key(other.m_key)
{

}
...
bool KeyPressEvent::getCurrentValue()
{
    return sf::Keyboard::isKeyPressed(m_key);
}
}
}













```

</td>
<td>
    
```c++
#pragma once

#include "QSFML_EditorWidget_base.h"
#include "Components/base/AbstractPressEvent.h"

#include <QObject>
#include <SFML/Graphics.hpp>

namespace QSFML
{
namespace Components
{
class QSFML_EDITOR_WIDGET_EXPORT KeyPressEvent : public AbstractPressEvent
{
        Q_OBJECT
    public:
        /**
         * \brief KeyPressEvent constructor
         * \param name, the name of this Component
         * \see Component::setName()
         */
        KeyPressEvent(const std::string &name = "KeyPressEvent",
                      const sf::Keyboard::Key key = sf::Keyboard::Key::Space);
        KeyPressEvent(const KeyPressEvent &other);
        COMPONENT_DECL(KeyPressEvent);

        void setTriggerKey(sf::Keyboard::Key key);
        sf::Keyboard::Key getTriggerKey() const;

    protected:
        // Reimplement this function which is used to trigger the fallingEdge, down, risingEdge
        // signals in the base class
        bool getCurrentValue() override;
    private:
        sf::Keyboard::Key m_key;
};
}
}


```
</td>
</tr>
</table>


### Updatable Component
If you need to update your Component, you have to derive your Component from `QSFML::Utilities::Updatable` to overwrite the `update()` function.

<table>
<tr>
<td> MyUpdatableComp.cpp </td> <td> MyUpdatableComp.h </td>
</tr>
<tr>
<td>

```c++
...
COMPONENT_IMPL(MyUpdatableComp);
MyUpdatableComp::update()
{
    // Update stuff
}







```

</td>
<td>
    
```c++
class MyUpdatableComp : public QSFML::Components::Component, public QSFML::Utilities::Updatable
{
    public:
        MyUpdatableComp(const std::string &name = "MyUpdatableComp");
        MyUpdatableComp(const MyUpdatableComp &other);
        COMPONENT_DECL(MyUpdatableComp);
    protected:
        /**
         * \brief update will be called once per frame
         */
        void update() final;
};
```
</td>
</tr>
</table>


---

## Instantiating Components
Components have to be created on the heap.<br>
Create your Components in the constructor of your GameObject and add them to the GameObject.<br>


> :bulb: **Component lifetime**<br>
> You don't have to worry about deleting Components once you added it to a GameObject, <br>
> A component is deleted from the object that contains it.


```c++
CustomObject::CustomObject()
    : QObject()
    , GameObject("CustomObjectName")
{
    // Create a square shape
    m_shape = new QSFML::Components::Shape();
    m_shape->setPoints({
        {-50, -50},
        {50, -50},
        {50, 50},
        {-50, 50},
        {-50, -50}});
    m_shape->setFillColor(sf::Color::Green);
    m_shape->setFill(true);

    // Create a mouse follower component
    m_mouseFollower = new QSFML::Components::MouseFollower();
    connect(m_mouseFollower, &QSFML::Components::MouseFollower::mousePosChanged,
            this, &CustomObject::mousePosChanged);

    // Add the components to this object.
    addComponent(m_shape);
    addComponent(m_mouseFollower);
}
```

After you added the Components and/or child objects, they are in the queue to be added to the object.<br>
They are added before the first update call from the Scene.<br> 
Before that, Components can't be searched from the object.<br>
If you have to search Components from a object that has not updated its Components, you have to call the `obj->updateObjectChanges()` function.<br>

---

## Deleting Components
If you need to delete a Component, call the `component->deleteLater()` function.<br>
This will remove the Component from the GameObject it is contained in and deletes it on the next update of the Scene.<br>

> :warning: Never call **delete** on a Component or GameObject.


## Interface to the parent GameObject
It can be usefull to have access to the GameObject that contains the Component.<br>
You can call the Parent using `component->getParent()`.<br>
Some functions are directly connected to the parent.<br>
For example `getMousePosition()` will call `m_parent->getMousePosition()` from the component.<br>
Just calling `getMousePosition()` makes it easy to get the mouse position from the parent.<br> 
Have a look in the `Component.h` for more infos about these functions.<br>

## Logging to console
[click here to learn more](Logging.md/#logging-in-a-component)

