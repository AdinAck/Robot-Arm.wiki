# Getting Started

## Using the robot arm for the first time

### On the desk
Locate the red power switch by the side of the robot arm, toggle it to the *reset* position.

If it lights up, and you see green lights on the motors, the robot arm is being powered.

Next, plug the USB cables coming from the arm, into the front USB ports of the computer.

### IMPORTANT
Make sure to power the Robot Arm before plugging it into USB, and make sure USB is unplugged before powering the Robot Arm off.

### On the computer
On the Desktop, look for a folder called `Robot-Arm`.

This folder contains all of the Robot Arm code, which is this repository.

Run the `main.py` file.

If all goes well, a terminal window should open, and a graphical interface should appear.

![](assets/control%20panel.png)

## Using the GUI
The GUI you see in front of you is the *Control Panel*.

This let's you manually move the Robot Arm, monitor it's position, and control modes.

Notice the *Emergency Stop* button in the bottom left corner. This button will disable all motors instantly.

The target sliders allow you to position the Robot Arm, but also reflect when widgets move the Robot Arm. These sliders will *always* represent the current target position of the Robot Arm.

In the menubar, you will see 2 options, *FIle* and *Tools*.

- File - For opening and saving job files.
- Tools - For controlling the robot arm, changing settings, opening widgets, etc.

### Tools

#### Calibration Wizard
For initial setup or recalibration, use the *Calibration Wizard* to calibrate the Robot Arm.

Carefully read the instructions displayed in the wizard, it will guide you through the process.

**Keep in mind that the Robot Arm WILL move itself**

#### Record Job
...

#### Motor Configuration
![](assets/motor%20console.png)

#### Visual
![](assets/visual.png)

The *Visual* tool displays the following:
- Target position of the Robot Arm. (dashed blue line)
- Current position of the Robot Arm.
- Torques exerted by each joint.