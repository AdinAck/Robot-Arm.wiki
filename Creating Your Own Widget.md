You may be getting tired of the same boring old widgets that come with the Robot Arm Software Suite. If you have a custom application for the arm, or are simply interested in  creating custom programs that utilize the Robot Arm, you will be happy to know that the Robot Arm Software Suite comes with an easy to use Widget abstraction layer for just this.

## Example Creation Procedure
Let's create a simple widget that makes the Robot Arm dance when a button is pressed.

### Imports
Look in the file `my_widget.py`.

Widgets use the `tkinter` library for the GUI. It is expected for you to know how to use this library. ([Tkinter](https://docs.python.org/3/library/tk.html))

We must import the `Widget` abstract class from the `widgets` module in order to create our custom widget class. ([Abstract Classes](https://docs.python.org/3/library/abc.html))

```python
import tkinter as tk
import tkinter as ttk

from lib.widget import Widget
```

### Class Definition
We are going to create a class to represent our widget, this class must inherit the `Widget` class in order for us to have access to the Robot Arm controls. ([Inheritance](https://docs.python.org/3/tutorial/classes.html#inheritance))

```python
class MyWidget(Widget):
    ...
```

If you hover over `Widget`, you will see the documentation on the `Widget` class.

It shows what we have access to and what functions we are required to implement as a conforming child of `Widget`.

The `setup()` function runs once when the widget is opened.

#### Defining Setup
Treat this as if it were the constructor of the widget. Create the UI elements, initialize variables, etc. ([Constructors](https://docs.python.org/3/tutorial/classes.html#class-objects))

There is no need for overriding `__init__()`, in fact it is discouraged, just use `setup()`.

### Moving the robot arm
An attribute available to us is a `Control` object.

This object provides us with *controls* for the Robot Arm. Hover over it to see the entire list of functionality.

To move the Robot Arm, we will invoke the `move()` function.

```python
self.control.move(x=5, y=10, r=1, e=100)
```

*Moves the Robot Arm to x, y, r, and e coordinates, leaving z the same.*

### Complete Example
```python
import tkinter as tk
import tkinter.ttk as ttk

from lib.widget import Widget


class MyWidget(Widget):
    # our setup function creates and integrates some UI elements
    def setup(self):
        # the parent of our elements is 'self' because our class is a tk window
        ttk.Label(self, text='Hello, World!').pack( # create and pack a label
            padx=10, pady=10
        )

        self.button = ttk.Button(  # create a button
            self,
            text='Button',
            command=self._callback # and bind it to a callback
        )
        self.button.pack(padx=10, pady=10) # pack button

    # just a regular old function that we want the button to execute
    def _callback(self) -> None:
        self.control.move('smooth', x=0, y=20) # move the arm to 0, 20, z=0, r=0, e=0
```

## Threading
For advanced users, the Robot Arm Software Suite supports threaded Widgets, and provides some utilities to help you with this. ([Threading](https://docs.python.org/3/library/threading.html))

In `lib.utils` there is a `threaded_callback` function intended to be used to decorate callback functions. ([Decorators](https://peps.python.org/pep-0318/))

```python
from lib.utils import threaded_callback

@threaded_callback
def my_callback(self):
    ...
```

For callbacks that take a long time, or should be run asynchronously, using this decorator will prevent the UI from freezing while the callback is running.

### Complete Example
```python
import tkinter as tk
import tkinter.ttk as ttk

from lib.widget import Widget
from lib.utils import threaded_callback


class ThreadedWidget(Widget):
    # our setup function creates and integrates some UI elements
    def setup(self):
        ttk.Label(self, text='Hello, World!').pack( # create and pack a label
            padx=10, pady=10
        )

        self.button = ttk.Button(  # create a button
            self,
            text='Button',
            command=self._callback # and bind it to a callback
        )                     
        self.button.pack(padx=10, pady=10) # pack button

    # a callback function that is executed in a separate thread
    @threaded_callback
    def _callback(self) -> None:
        self.button.config(text='Working...') # change the button text
        self.button.config(state='disabled')  # disable the button

        self.control.move('smooth', x=0, y=20) # move the arm to 0, 20, z=0, r=0, e=0

        self.button.config(state='normal') # enable the button
        self.button.config(text='Button')  # change the button text back
```