# Creating Your Own Widget

You may be getting tired of the same boring old widgets that come with the Robot Arm Software Suite. If you have a custom application for the arm, or are simply interested in  creating custom programs that utilize the Robot Arm, you will be happy to know that the Robot Arm Software Suite comes with an easy to use Widget abstraction layer for just this.

## Example Creation Procedure

Let's create a simple widget that makes the Robot Arm dance when a button is pressed.

### Registering the Widget

In the directory `widgets/third-party` create a python file `my_widget.py`.

In the directory `widgets` append "my_widget" to `registry.txt`.

### Imports

Edit the file `my_widget.py`.

We are going to create a class to represent our widget, this class must inherit the `Widget` class in order for us to have access to the Robot Arm controls.

Our widget will also be using tkinter, so include the following imports at the beginning of the file:

```python
import tkinter as tk

from lib.widget import Widget
```

### Class Definition

When declaring our class, we must inherit the Widget class:

```python
class My_Widget(Widget):
    ...
```

If you hover over `Widget`, you will see the documentation on the `Widget` class.

It shows what we have access to and what functions we are required to implement as a conforming child of `Widget`.

The `setup()` function runs once when the widget is opened.

#### Defining Setup

stuff idk

### Moving the robot arm

An attribute available to us is a `Control` object.

This object provides us with *controls* for the Robot Arm. Hover over it to see the entire list of functionality.

To move the Robot Arm, we will invoke the `move()` function.

```python
self.control.move(x=5, y=10, r=1, e=100)
```

*Moves the Robot Arm to x, y, r, and e coordinates, leaving z the same.*
