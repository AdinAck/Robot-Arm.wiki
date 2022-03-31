# [CAD Model](https://cad.onshape.com/documents/29fa53df151b2f7acb6ff2ed/w/19d051a93780b624dad2efb7/e/04b817f1d9548932f3d74387?renderMode=0&uiState=6239fb118e42d8533661aeb5)

Click on the link above to view the robot arm on your web browser!

## Animating Joints

1) Click into the search bar in the top left and type in "motor spin"

2) Right click on any of the "Motor Spinny" joints and click on animate 

3) Press the play button

![](assets/2022-03-31-11-21-15-image.png)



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

There were four types of motors that we could use: Steppers, Servos, DC Motors, BLDC Motors. 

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

- Could be expensive

- Have to make our own motor controller or buy a super expensive one

## Motor Design

Obviously we chose to go with Brushless DC Motors and it was a great choice. We went with these surprisingly cheap [Emaxx 4114 gimbal motors]([EMAX GB4114 Brushless Gimbal Motor Hollow Shaft 42KV 85T | Emax](https://emaxmodel.com/products/emax-gb4114-brushless-gimbal-motor-hollow-shaft-42kv-85t)) at 8$ each. Unfortunately, they are out of stock now :(. The motor controllers that Adin designed are about \$40 a pop so each joint motor only cost us about \$48 which is pretty darn cheap for the amount of power and speed that these motors have. 

The actual Motor design has to be the best representation of the collaboration between me and Adin. We needing a housing to protect the motor controller, constrain the magnet, and provide mounting points to attach the motor to our robot arm 

The final design is really compact and does a great job of housing the motor. It has a snap on lid which covers the ugly bolts and provides easy access to the board. 

It also has mine and Adin's logo on it!

![](assets/2022-03-23-11-41-11-image.png)

<img src="assets/2022-03-23-11-40-56-image.png" title="" alt="" width="259">

# Belts

## First Version of Robot Arm

At first, I simply attached all the motors to each joint because simple is always better. But the second we put it all together in real life, the LEAN from the sheer weight of each motor was unbeareably bad. Not only that, but the massive rotational inertia that these things had caused some other problems like shaking and slow movement. Unacceptable!!

<img src="assets/2022-03-23-12-03-08-image.png" title="" alt="" width="333">

![](assets/2022-03-29-13-40-04-motorshakey.gif)

## Second Version (GT2 Belts)

I realized through an interesting belt-arrangement, the exact same robot arm could be achieved with belts. It moved the Center Of Gravity much closer to the center of rotation and decreased it's rotational interita of the arm by a really large factor. 

<img src="assets/2022-03-23-12-04-23-image.png" title="" alt="" width="490">

The Second Version used GT2 Belts, the same ones that 3D Printers use. Unfortunately, they do not handle torque that well and they were extremely prone to stripping even though they were tensioned.

## Current Version (MCMaster belts)

Current version uses MCMaster's 0.2" pitch belts which give us all the benefits of the GT2 Belt (thin and easy to bend) whilst being much harder to strip due to bigger teeth. 

![](assets/2022-03-23-16-42-10-image.png)

![wrist joint.gif](C:\Users\mingw\Downloads\wrist%20joint.gif)

![end joint.gif](C:\Users\mingw\Downloads\end%20joint.gif) 

# Elevator

In order to reduce the load that the motor in charge of the z-axis of the arm would have to face we used a lead-screw design (like the ones on all 3d printers) and 3 linear rods with linear bearings attached to the elevator. Although it is a little slow, the top motor does not have any issues at all lifting the entire arm. 

![](assets/2022-03-29-13-36-47-elevatorupanddown.gif)

# Material Selection

Virtually 95% of the entire robot arm is made from 3d printed PLA plastic that was printed on my Prusa I3 MK3S. 

## Aluminum parts

There are some aluminum parts on the Robot Arm that were milled from the Omio CNC Mill from UCSD's makerspace. These include the motor tensioning plates and plates "embedded" inside of the motor housing. We needed to use aluminum here because the force that the belts exerted onto the motors was immense and often bent PLA plastic even when printed with high infill.  

![](assets/2022-03-25-11-48-41-image.png)

## Steel Parts

The Elevator was all made with Steel or brass parts (Linear Rails, Lead Screw Rod, Lead screw nut) purchased from Amazon. For obvious reasons these can't be 3D printed.

## Carbon Fiber

The arm is made out of 6mm square carbon fiber rodsalso bought from Amazon. These things are dirt cheap but incredibly strong and lightweight, whilst looking very nice.

![](assets/2022-03-25-11-53-36-image.png)

# Gripper

## First Gripper Version

First version was a 4-bar design where a MG995 servo was powering one side, and the other side was kept in sync by a set of gears. I realized that the main issue with this is that as the gripper is closing, it moves closer towards the ground which only complicates grabbing something. It should simply move them closer together without moving downwards or upwards. 

![](assets/2022-03-29-13-48-28-servo4bar.gif)

## Second Gripper Version

Second version fixes that main problem by using a cam mechanism on a set of steel M3 rails as a set of guides. Unfortunately they do not slide well and tend to seize and stop working. Plus servos are annoying, so one more redesign was needed. 

![](assets/2022-03-29-13-48-16-linearrotatingcam.gif)

## Third Gripper Version

![](assets/2022-03-29-13-50-07-currentgrabberversion.gif)

This third design improved upon the previous problems.

### Sliding Mechanism

Instead of sliding on metal rails with a bearing, the current version simply slides on plastic flanges (circled in red) that stick out. After applying some grease, these work really smoothly!

![](assets/2022-03-30-20-18-01-image.png)

### Rack and Pinion

Instead of a CAM mechanism like in [[#Second Gripper Version]], these use a rack and pinion gear to apply an equal amount of force on the gripper at all states, which is ideal because we are picking up objects that vary in their size . Also it just looks cooler in my opinion. 

### Motor Design

We replaced the regular servo motor with a smaller gimbal motor (insert link here to new motor) , however there was a major complication with this. At first the motor ouput was directly attached to the pinion gear. However, it turns out that the motor had to exert so much energy just to hold an object, that it was heating up and melting the 3D printed plastic. The new motor housing incorporates a two stage herringbone gear reduction that is approximately 1:4, 

![](assets/2022-03-31-11-23-34-GearRatio.gif)
