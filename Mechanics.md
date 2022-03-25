[CAD Model](https://cad.onshape.com/documents/29fa53df151b2f7acb6ff2ed/w/19d051a93780b624dad2efb7/e/04b817f1d9548932f3d74387?renderMode=0&uiState=6239fb118e42d8533661aeb5)

# SCARA Robot Arm Design

## Design selection

What is the main difference between these two types of robot arms? 

<img src="https://global.yamaha-motor.com/business/robot/lineup/application/ykxg/img/index/img09.gif" title="" alt="SCARA robots (Application examples) - Industrial Robots | Yamaha Motor Co.,  Ltd." width="358">

Scara Robot Arm

![Mechanical Arm GIFs - Get the best GIF on GIPHY](https://media0.giphy.com/media/v4sOCVX9Dhsv6/giphy.gif)

Generic Robot Arm 

The Generic Robot Arm has to fight against gravity and exert an incredible amount of torque on its joints just to hold the robot arm in one position! Choosing the correct design of robot arm to go for was the most important part of the design process as it outlined the obstacles that we would have face later on. 

Although not as cool, the SCARA Arm was the optimal choice since a decrease in load on the motors means faster movement and a more capable robot arm. 

## Motor Selection

There were three types of motors that we could use: Steppers, Servos, DC Motors, BLDC Motors. 

### Stepper Motors

<img title="" src="https://m.media-amazon.com/images/I/61Q8kZ-ERZL._AC_SY355_.jpg" alt="Amazon.com: STEPPERONLINE Stepper Motor Nema 17 Bipolar 40mm 64oz.in(45Ncm)  2A 4 Lead 3D Printer Hobby CNC : Industrial & Scientific" width="185" data-align="center">

Pros: 

- Cheap 

- Easy to control

Cons: 

- Very noisy

- Not Smooth rotation because it had to go in "steps"

- No feedback on the position of the shaft (if we forcefully move the robot arm we would instantly lose positioning)

- We would need a bulky stepper motor driver

### Servos

<img title="" src="https://www.pitsco.com/sharedimages/product/icongo/iCg_39197_180degServo.jpg" alt="TETRIX® MAX Standard-Scale Servo Motor (W39197)" data-align="center" width="320">

Pros: 

- Cheap 

- Built-in-Gearbox meant enough torque

Cons: 

- Super slow

- Gears (Noisy and loss of energy)

- They only have a fixed amount of rotation 0&deg;- 180&deg;

### DC Motors & Encoder

<img title="" src="https://a.pololu-files.com/picture/0J10466.1200.jpg?e0572c52ed3eef68d09565719aad7a1b" alt="Pololu - 50:1 Metal Gearmotor 37Dx70L mm 12V with 64 CPR Encoder (Helical  Pinion)" data-align="center" width="360">

Pros: 

- Cheap

Cons: 

- Literally no torque so we would either have to get a gearbox or make one ourself

- Super noisy 

- Old technology 

### BLDC Motors

<img title="" src="https://shop.iflight-rc.com/image/cache/catalog/product/GM6208/6208-brushless-gimbal-motor%20(6)-1000x1000.jpg" alt="iPower Motor GM6208 150T Brushless Gimbal Motor" data-align="center" width="398">

Pros: 

- Powerful with FOC (Field Oriented Control) 

- Spin really fast while maintaining high torque

- All professional industries use this 

- High efficiency

- Silent

Cons: 

- Expensive 

- Have to make our own motor controller

## Motor Design

Obviously we chose BLDC and it was a great choice.

The Motor design has to be the best representation of the collaboration between me and Adin. We needing a housing to protect the motor controller, constrain the magnet, and provide mounting points to attach the motor to our robot arm 

The final design is really compact and does a great job of housing the motor. It has a snap on lid which covers the ugly bolts and provides easy access to the board.

![](assets/2022-03-23-11-41-11-image.png)

<img src="assets/2022-03-23-11-40-56-image.png" title="" alt="" width="259">

# Belts

## First Version

At first, I simply attached all the motors to each joint because simple is always better. But the second we put it all together in real life, the LEAN from the sheer weight of each motor was unbeareably bad.

<img src="assets/2022-03-23-12-03-08-image.png" title="" alt="" width="333">

## Second Version (GT2 Belts)

I realized through an interesting belt-arrangement, the exact same robot arm could be achieved with belts. It moved the Center Of Gravity much closer to the center of rotation and decreased it's rotational interita by a large factor. 

<img src="assets/2022-03-23-12-04-23-image.png" title="" alt="" width="490">

The Second Version used GT2 Belts, the same ones that 3D Printers use. Unfortunately, they do not handle torque that well and they were extremely prone to stripping even though they were tensioned.

## Current Version (MCmaster belts)

Current version uses MCMaster's 0.2" pitch belts which give us all the benefits of the GT2 Belt (thin and easy to bend) whilst being much harder to strip. 

![](assets/2022-03-23-16-42-10-image.png)

![wrist joint.gif](C:\Users\mingw\Downloads\wrist%20joint.gif)

![end joint.gif](C:\Users\mingw\Downloads\end%20joint.gif) 

# Elevator

In order to reduce the load that the motor in charge of the z-axis of the arm would have to face. We used a lead-screw design (like the ones on all 3d printers) and 3 linear rods with linear bearings attached to the elevator.

# Material Selection

Virtually 95% of the entire robot arm is made from 3d printed PLA plastic that was printed on my Prusa I3 MK3S. 



## Aluminum parts

There are some aluminum parts on the Robot Arm that were milled from the Omio CNC Mill. These include the motor tensioning plates and plates "embedded" inside of the motor housing. We needed to use aluminum here because the force that the belts exerted onto the motors was immense and often bent PLA plastic even when printed with high infill  

![](assets/2022-03-25-11-48-41-image.png)

## Steel Parts

The Elevator was all made with Steel or brass parts (Linear Rails, Lead Screw Rod, Lead screw nut) purchased from Amazon. For obvious reasons these can't be 3D printed.



## Carbon Fiber

The arm is made out of 6mm square carbon fiber tubing also bought from Amazon. These things are dirt cheap but incredibly strong and lightweight. Since 

![](assets/2022-03-25-11-53-36-image.png)



# Gripper
