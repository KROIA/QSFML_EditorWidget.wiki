# Logging

> <img src="Images/Icons/chat.png" alt="TitleImage"  width="100" style="vertical-align:middle;"> 

---

 - [Open a Console](#open-a-console)
   - [Native Console View](#native-console-view)
   - [Qt Console View](#qt-console-view)
   - [Qt Tree Console View](#qt-tree-console-view)
   - [Plot to File](#plot-to-file)
 - [Logging in a GameObject](#logging-in-a-gameobject)
 - [Logging in a Component](#logging-in-a-component)

 ---

> <a href="https://github.com/KROIA/Logger"><img src="Images/Icons/external-link.png" alt="Logger Library Repository" style="vertical-align:middle;" width="40"></a> Logging is based on the [Logger library](https://github.com/KROIA/Logger). Visit it to learn it in detail.

## Open a Console 

#### Native Console View
The simplest console is the native console view. It's just a black console window.
To be able to receive log messages, a instance of the console view must be created.
Call this code in the constructor of your `MainWindow` or the `main.cpp`.

```c++
Log::UI::NativeConsoleView::createStaticInstance();
Log::UI::NativeConsoleView::getStaticInstance()->show();
```

#### Qt Console View
You can add a Qt Widget based console, for example:

```c++
Log::UI::QConsoleView::createStaticInstance();
Log::UI::QConsoleView::getStaticInstance()->show();
```

#### Qt Tree Console View
```c++
Log::UI::QTreeConsoleView::createStaticInstance();
Log::UI::QTreeConsoleView::getStaticInstance()->show();
```

#### Plot to file
If you want to stream the log messages to a file, you can create a `FilePlotter` instance.
As long as this instance exists, it plots all messages to the file.<br>

```c++
Log::FilePlotter plotter("logfile.log");
```


## Logging in a GameObject
By default if you call the log methodes on a GameObject: `this->log("MessageText")`.<br>
It will be in the context of the Scene the object is in.<br>
But a custom logger instance can be created for the GameObject. To do so, call `obj->createLogger()`.<br>
That function creates a logger instance for the GameObject. Every child object will now log to that logger.<br>
The logger has the same name as the Object.<br>
If you create custom loggers for all GameObjects within a object tree, than the loggers will be arranged to fit the same tree structure.<br> 
This is usefull if the `Log::UI::QTreeConsoleView` is used.<br>


## Logging in a Component
For easy debugging, you can print messages to the console.<br>
Each Component contains a interface to the logging system of the Scene.<br>
Logging is only available if the component is in a GamaObject that is contained within a Scene.<br>
Inside your Component, call: `this->log("MessageText")`<br>
