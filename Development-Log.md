**2025-10-18 13:05 UTC+2 @Home** Using mayday as practice platform for 3Shape 3d reconstruction
I could do SLAM. Use a camera and some 3d depth model to slowly build up a world model. around her. And visualize it in a gui. It would force me to interact with everything. Her movements. Make her move to look around. Figure out what she still does not know. To not have more in memory than necessary, but still somehow have an internalized version of it to help align the current view later. We can build up that foundation. TO much more easily align next time. To make sure we. Yes, there is so much I could do. But what can I do this hour, to move towards that? Just start a Maui project which loads an image and displays it? I am also just practicing architecture. All of my ideas. 

**2025-02-04 18:23 UTC+1 @Home** Trying to get back into mayday. I like having a project to work on, when I dont know what to spend my time on... Maybe i do know what to spend it on. I should apply to jobs, or prepare for jobs. I am just a bit lost from being sick with the flu for over a week now. So I grab this project as I have done so many times before. 

Anyway... I need some project of my own, to be experimental and practice what I preach and my ideas about how to tdd and how to build an application. And to practice with machine learning. 

I wonder how well Mayday could learn to move, to start with not walk, but just sway, 


**2024-09-29 15:08 UTC+2 @Home** Debugging why Tibia motor position is not calculated correctly
I should probably reduce the size of the legs. Especially the tibia. It struggles with torque. Also femur could be tighter. But for now it is ok. And, I could build in fail safe, checking for load spikes. This is one of my most frustrating parts of mayday. Could also be a matter of voltage drain, but I dont think so, because it doesn't seem to be problem otherwise.

In general, making mayday more compact, would probably make her more appropriately powered.  


**2024-09-29 12:51 UTC+2 @Home** Debugging why Tibia motor position is not calculated correctly
I should have some more unit tests. But also. Why are my current unit tests not working? I guess i mean, I should have some integration tests, proving that the result from the actual motors are actually correct. 

What I test manually, I could also do automatically. 



**2023-12-11 11:12 UTC+1 @work** TDD'ed getting origins of joints

I settled on a Vec3 implementation, which encapsulates use of numpy. 
I implemented Side and LegPosition, as defining the origin of each leg


Here is a quite good and simple introduction to how to use quaternions for rotation in practice
https://wiki.ros.org/tf2/Tutorials/Quaternions


**2023-11-25 20:21 UTC+1 @home** Implementing redesigned architecture

I am working on using URDF to model the physical structure of the robot, since it has everything i think I need for a long time. Most of what I want is forward kinematics, knowing where the different links are, in an easily describable way. And I already have that description in urdf.xacro. I have little need to model it in my own code. 

This tutorial on using URDF in python seems like a really good place to start. 
https://docs.ros.org/en/iron/Tutorials/Intermediate/URDF/Using-URDF-with-Robot-State-Publisher.html



**2023-01-30 23:30 UTC+1 @home** Finished mounting new femurs and running tests
Finally got back to the project. I decided to make the barrier smaller, by always having it on my desk, albeit in a cleaned up state, but with the computer ready. I mounted all the new parts, and they work great. Mayday is much tighter now. But still, the femur being split in two gives less rigidity. But then again, why do I need it? I am not gonna do precision anything. It is just built in compliance. I should really add threadlocker to the servo screws though, they seem to come loose all the time. 

I ran the unittests, and only the end-to-end test failed, something was wrong when receiving the response of a read command. Maybe because I upgraded to python 3.10. Or did I? Anyway, 3.11 is out, I should upgrade again and fix this bug. 

It's good to be back. 

**2021-02-09 23:30 UTC+1 @home** Thinking About Wireless Chargning and Why I Am Doing This Project
A blocker for me was that I couldn't wirelessly charge with only 5w, but, really, I can if I can go into sleep mode, or turn off. But, I think I researched that raspberrian did not have a low power mode, but it should be possible to figure out, otherwise, with at different SoC, like jetson or edison. Then, I could just go to sleep on the charger, and take my time. 

Really, I should go over to using a battery, It would be closer to the mvp and nicer to work with. Just plug or unplug, maybe with a switch underneath, and a charge port for topping up after working with it. But, ofcourse, the power adapter is also ok for now. 

I keep feeling that my robot is stupidly simple. It is so mecanically simple. I chose many things based on aesthetics, not engineering or performance. The crab hexapod formation, is not good for locomotion, but looks cool. That is ok. I could optimize it a bit, for more space for each leg, that would help with locomotion, but compared to a quadropod, it is till lacking. It is not very weight optimized. I could use more carbon fiber, like wrapping it, printing in soluble material that would disappear, or simply with internal plastic isogrid, and external carbon fibre skin for strenght. The internals is basically just to avoid buckling. It does not take much. This would improve weight. But, what also weighs is batteries. I should really optimize for performance and not range. I don't really care about range, since it can just go charge. It has no purpose, it does not need to move for hours, it should just live. most of its life could consist of "sleeping". But I want it to jump. I want it to perform. But I also want it to navigate and move. I basically want it to move in a beautiful way, which is where training, modelling and intelligence comes in. That is basically mostly software. Fusing modelling with the physical robot. learning its physical paramters, to get them into the model. I could play the same motions, and measure the inertia of the real robot automatically, the rotational moments, instead of calculating them in fusion. I would get resistances "automatically". It would probably be a lot of complicated work, but it would be best. I want to learn its movements. Its leg movements. For that I need reinforcement learning. For the reinforcement, I need to be able to tell it what is "better". For that I need to know its pose. I don't have that for the physical robot. Or do I. Yes, with the forward kinematics of the legs, given the flat ground and the accelerometer telling me what is up and down. Then I could indeed learn on the physical robot. Except, research tells me it is not easy. Many have tried. Google is trying. What do I have that give me a change to succeed? I don't know. But I wanna at least try. This was the main reason I started this project. To get organic movements. I thought out the main idea behind the control system, using goal position and speeds as input to neural network.  


**2021-01-16 11:00 UTC+1 @home** Getting back into coding
I have been very focused on mechanics the past month. Studying gearing and materials. I really want a wide diameter low gearing motor with planetary gears and capstan connection to knee, so leg is as lightweight as possbile. I want carbon fiber plate coxa and femur, cnc cut from carbon fiber plate. I want to wrap a thin tibia mold in a single continuous strand of carbon fiber in designated rove. Plastic will be the sandwitch material, and the contiuous fiber woven in 3d would be insanely strong and light. But I am far away from that, because Mayday does not even walk yet. She is plenty capable of moving for now. I need to get her software in shape and start learning how to walk. Then I can consider spending money on the coolest mechanics. I haven't even stresstested my current form. So far, it is too strong. And weight wise, I have the most to gain from using different lightweight servos and battery, not the structure. I haven't even tried nylon yet. 

Today I committed the tons fo active changes. I should really clean up better. Make smaller changes. The tests aren't even working now! Then I should try to connect to ros and tf, so I can calculate her body pose. That would be a first step to controlling body pose. 

**2021-01-01 21:50 UTC+1 @home** Fishing line as tibia joint connection
In order to move the tibia servo to the coxa position, I could use capstan drive system using high strengtt fising line to make the tibia move, even with built in gearing, since it needs less torqu than the femur joint. I an not interested in precision, but rather speed and torque


**2020-11-28 21:50 UTC+1 @home** Transport box padding #2
The first version of the 1.2mm nozzle print separated at the layers and also buckled on the long flat sides. So, I am printing with 0.6 mm. nozzle instead. I am not that much in a hurry. And I am adding a bit of manual support on the long edges. Maybe, I can even just not print the edges, if I model it correctly...  Also I am thinkint to stand her up a bit, to get more space in the sides. Yes, I loose a bit of space at the bottom, but, I use more of the lid. I also want to mold the thorax bottom and top and put that in the lid, so it is mostly supported on that instead of the joints. Also, I am thinking to just print low hight at bottom and in lid, which should be adequate support. Although I really liked the look of the perfect 100mm flat black padding. Yes, that just looks better. I can save plastic and hassle by just not printing the back edges. Hmm, I could also make the top parts as lids, much like on the Informetics and Dryp logos I made... Then they would be proper boxes. I could just refrain from printing bottoms instead. Just have a bit of a brim.

**2020-11-23 20:30 UTC+1 @home** Transport box padding

Received transport box today. Nice.

It could be efficient to simply 3d print the padding of the box, to perfectly fit Mayday. Four squareish sections should be sufficient. If I print it in semiflex, then it would be self dampening. But how Do I support her from the top? Maybe a folding system. Could also just be in the lid. 

A cool idea is to have her step into the box herself. Like, going to sleep. It should be possible with preprogrammed movements, given neutral starting position. Or with recognizing a fixed size QR code on the front of the box for pre-positioning. It could be cool if she would step in, the turn around and sit down, like a dog in its basket. If the lid was motorized, it could even automatically close. I could install a big battery in the case and wirelessly charge. Or th box could have a cable for a wall plug for charging. 


**2020-11-23 00:45 UTC+1 @home** Størrelse til transport kasse 

LxBxH  0.34x0.38x0.11
Hun er bredere end hun er lang. Plus, der skal være plads til ps4 controller og værktøj. 


**2020-11-22 21:25 UTC+1 @home** Extracted Component Class PortHandler

I had already started the work of extracting protocol specific function to a separate class, to make testing for the DynamixelAdapter easier and more abstract. This time I continued to tdd read_state, but it does many things at once, so it was a bit difficult. Maybe I should clean it and mock out the functions.



**2020-11-22 14:14 UTC+1 @home** Cable Management

I figured out that I can srink wrap the wire between coxa and femur dynamixl and put it back into the channle into the thorax, getting it out of the way. Some of them are crossed over though, so I need to fix that. It would also be simpler if the chennel was exactyly at the split line, so it could be filled with one half off.

I also figured out that on the femur, using the through hold cable management of the dynamixel removes tension, and wrapping the cable once aroung the femur keeps it nice and neat on the inside of the femur.

There is an issue with the femur, given that the idler on the cable side takes the main amount of pressure from mounting it, because it is not flag. Really, it should have a stand-off ring.  

**2020-09-27 14:18 UTC+1 @work**
Got starting procedure to work yesterday. Very satisfying, but I want more. I want to manipulate the body posture. With a joystick.

Today, I looked at buying screws (again). See bucket screendump in evernote. I did not order yet because I want to go home to triple check the dynamixel body plastic screws.


**2020-09-21 21:45 UTC+2 @home**
Worked on making MaydayRobot constructor from other objects. Takes a list of legs, which has a list or AbstractMotors. But it is very much unfinished. But it feels good :) 
 

**2020-07-17 12:30 UTC+2 @home** 
Formatted my pc and installed ubuntu 20.04 some weeks ago, there are bound to be some snags in the wake of that.

Installed ros2 a few days ago, check install_ros2.sh for steps. It went smoothly

Redownloaded dynamixel-sdk from and installed using this guide: https://emanual.robotis.com/docs/en/software/dynamixel/dynamixel_sdk/library_setup/python_linux/#python-linux

Tested the dynamixel-sdk/python/tests/read_write.py on mayday and the leg moved. So there is potential for getting things to work.

At home with my parents, I restarted completely in a TDD manner, but now I think it is probably better just begin testing what I already have. Starting from scratch is also a loooong process.


**2020-04-13 14:00 UTC+2 @home** 
I am feeling overwhelmed by the complexity of this project. I want to scale back. I realised that I need access to an accelerometer in order to learn body movements on the physical robot, because it needs to know its orientation in order to figure out which of its legs are lowest. I do have the raspebery pi sensehat. But to use that, I need to couple up the motor driver to the RPI and then steam movements to the learning computer over wifi or something. I guess, I could simply see the sensehat and the motors as separate sensors, and send both to my laptop using usb cables, or wifi. It should easily be fast enough for slow control. But I could also focus on learning in simulation, and just move in a simple way in reality for now. Then, at some point, try to tune simulated movements to real movements. Like DRL(drone racing league) where they gave the real machines the same commands as the simulated ones and compared the actual movements. I know it is way too complicated for me. But a boy can dream.   Remember, I only want to learn body orientation and position, I am not attempting to walk. 

But where to start? Do I really need inverse kinematics? Like, use moveit? that is quite complicated. But it would give me body pose. I could start by hardcoding body trainsitions. Like from sitting, to standing to... But this would be tedious, and not scale to what I want, which is smooth movements.  I kindof still want to try to use a nn to learn the leg movements It should be possible. At least for standing still. For now. And I am developing my ML skills all the long. But I would probably get a cooler robot pet faster if I did inverse kinematics and 'just' followed the moveit! wizard. But what I want is code that learns. I just want to start with body pose movements. The legs should do the same for +-z. For pitch, it is simply a mirroring. It should not be hard to learn. But I need to make the whole learning setup. I could do the hardware only version, but I doubt it would learn much. With simulation, I could make a baseline, then finetune on hardware. A big problem is collision. How do I know if somthing has collided? Simply from torque? I guess, a sudden torque spike would indicate an impossible movement. It could work. But in simulation I could learn a basic collision map because rviz or gazebo tells me what parts are colliding. Then it would mainly need fine tuning in the real world. 

It would also be nice to work towards a self contained robot. With rpi and battery. Then it could be turned up, wakeup and standup ready and with random movement. It could be remote controlled through ros on the wifi. 


**2020-03-27 02:00 UTC+1 @home**
possible alternative for learning movements usin openAIgym: https://github.com/nicrusso7/rex-gym

**2020-02-23 11:00 UTC+1 @b&w**
I want to get to the point where I can connect to the robot, get and set values. Then I "just" need to make the nn find actual usable values. 

I finished, though without testing, the mapping of input and output to nn. Now I need to actually do the nn.  


**2020-02-15 23:45 UTC+1 @Markmandsgade**
Had a very productive day. Worked on mapping input and outputs from dynamixels to nn. Finished DxlController class. Still in progress using that class for feeding nn. 

I was thinking a lot about how the reinforcement nn should train, in practise. What I arrived at was that is should run through training scenarios with a initial pose and a goal pose, with the loss function optimizing final distance to goal pos, elapsed time, energy spent i.e. integrated torque. To limit the robots speed of movement, i added thorax pos and ori speed limit as inputs. Maybe I should add joint max speeds as well, to limit limb flailing. Or would that follow from thorax limits. I am thinking these limits should be the maximum speeds per scenario.

In real life, the robot will receive new goal positions constantly, combing from the global motion control algorithm. I wonder, how does this separation of control impact how the movements will look. An example is that the robot should be able to follow a face with its camera. Probably, most of the time the face only moves a little in the frame, so the goals will change slowly, and the motion control nn will never hits its vel limits, becaue the robot has inertia. But if a face comes into frame, the robot will try to focus on that as quickly as posible, i.e. the goal pose is far from the present pose. Here, the vel limit input will kick in. I guess I have just reasoned myself into a sense of security that this crontrol scheme will work fine. 


**2020-02-03 00:15 UTC+1 @Markmandsgade**
reinstalled dynamixel_sdk using this link http://emanual.robotis.com/docs/en/software/dynamixel/dynamixel_sdk/library_setup/python_linux/. Now it imports as "import dynamixel_sdk" unlike before where there was an import error on "import dxl_sdk".  I don't understand how it used to work, and I hope it still works now.

I have created a script "dynamixel publisher" to read periodically from dynamixels and publish to ros. Still neeeds the loop and the publisher part, but it has take all the dynamixel parts from "initiate_legs.py" and cleaned them up and put them all in a one class, dynamixel_controller. 

I have also cleaned up motion_control.py, making it ready to be the main python script. 


**2020-02-02 15:00 UTC+1 @b&w**
Spent a long time finding my way back into the code. The right script is motion_crontrol.py which runs a robot object, which in its constructor does everyting to initialize the robot and start the indleing loop, waiting for body position commands. 

TODO work through constructor, getting everything to work, initializing the legs through subscriber and publisher etc, all the way to running the nn in a loop. 


**2019-12-05 23:00 UTC+1 @Markmandsgade**
I messed around with roslaunch, trying to get back to the simulated robot working. After fixing a few errors, it does work, though it fails to start sometimes, but then I just run it again. 

It is nice to have rviz to show the robot state. I dont need gazebo to have this. It uses the states published and the xacro model I could publish those states directly from the dynamixels if I wanted. 

I want to move towards the real robot. It is okay to work with the simulation, but my premise was that I could't train anything on the real robot, but now with my new goal of simply making the body move properly, I think I can. For that, I technically don't need any ros. It would be nice to use it, to abstract away controls and separate som stuff.

I also found the mayday_control/scripts/motion_control.py script that seems to be a nice place to start for moveit forward kinematics because it already has the robot model imported.

**2019-12-04 22:00 UTC+1 @Markmandsgade**
Todo just just moveit to sample dynamixel data for real time estimation of body pose. With this I will have the goal of my nn.
Then move legs to optimize goal

Cleaned the code a bit


**2019-11-29 07:00 UTC+1 @Markmandsgade**
Dora is here for python tuition. I will work on Mayday. 
Todays TODO:
- write at nn model that takes body position as input an outputs motor movements
    - this is reinforcement learning. There are no labels. And actually, the output is not a leg position, but series of leg positions over time, to get to a series of body position over time. 
    - The objective function is still how far the truth is from the goal. But how far the desired movement speed is from the true movement speed over time. Speed should be a setting though. The goal will always be a skalar (xyzrpy), but this can change. The speed will also be a scalar (xyzrpy) of how fast the goals should be reached.
    - 
- use moveit to get body position from leg position. Just assume lowest 3 legs to be on the floor.
- make dataset of desired body position.
 

**2019-11-29 07:00 UTC+1 @Markmandsgade**
It seems like i really need to cool mayday down because of the rp4 power consumption. Probably vents on the belly and some big heatsink. https://www.youtube.com/watch?v=AVfvhEJ9XD0

I really want to put touch sensor on her back. But maybe accelerometer or the microphones can detect it aswell. Especially with a nn for classifing the events. 


**2019-11-28 22:00 UTC+1 @Markmandsgade**
Screws for Mayday:

**dynamixel faces:** <br/>
8 * 2 motors * 6 legs = 96 + extra 10 = 106 <br/>
max 4mm deep.4 mm holes through plastic. 4mm holes in dynamixel. Must be counter sunk. substract head height. = 8mm overall<br/>
Special thread, for plastic<br/>
M2.5 thread<br/>

**body to dynamixel:**<br/>
4 * 1 motors *6 legs = 24 + extra = 34<br/>
12mm hole in dynamixel. same as above but 10(to 12) mm plastic hole = 24 mm.<br/>
M2.5 thread<br/>

**dynamixel servo head:**<br/>
8 * 3 motors * 6 legs = 144 + extre 10 = 154<br/>
3.5mm length max. 4mm outside screw hole. total 7.5 overall. 7 is better. <br/>
M2 thread. 


Buy small washers too.

**Original screws**<br/>
Horn screw<br/>
head: 3.3<br/>
thread: 2<br/>
length: 5<br/>


Horn center screw<br/>
head: 5+<br/>
thread: 3-<br/>
length: 5<br/>


Body screw:<br/>
head:4.2<br/>
thread:2.5<br/>
length: 5<br/>


Body Corner screw:<br/>
Head: 4.2<br/>
Thread: 2.5<br/>
length: 12<br/>


**2019-11-28 14:30 UTC+1 @Nordhavn**
I was researching how to wirelessly charge mayday from her nest. However, with raspberry pi 4 drawing 3w in idle mode, and standard wireless chargers maximum outputting 5w (info on rpi power consumption: https://www.tomshardware.com/reviews/raspberry-pi-4-b,6193.html), it would probably not work. I could try, maybe 5w can overcome 3w. If so, I would buy this from MicroElectronika (https://www.mikroe.com/qi-receiver-click). This article very well reviews a wurth 15w development kit, but it costs 1200+ dkk. https://www.element14.com/community/roadTestReviews/2558/l/wireless-power-design-kit-medium-power-review


Anyway, for now, I can just tuck her in myself. I will just need a sligtly larger battery to compensate for more inconvinient chargint. 

I was also thinking that her nest could be a near negative of her shape, with sloped sides, for easy locationing on top of the charging area.


For a sleep mode for rp4, I could add the sleepypi hat, https://spellfoundry.com/2019/08/12/sleepy-pi-2-and-raspberry-pi-4-compatibility/. They do not mention wattage, but since they say it is compattblle it should be fine. The usbc version is coming in november 2019, better compatible for rp4 https://spellfoundry.com/product/sleepy-pi-2-usb-c/.  Esentially, this turns rpi on or off. Then I guess it should wake when it is done charging. I could also just use a mosfet to cut power when charging starts. 

I could also just start with building nice spring loaded charging ports, what will connect to the underbelly of Mayday. Then I will not have power problems, but I will have connection problems. . Anyway, she is nowhere nere close to navigating around by her self, so there is no need for wirelesscharging, because she will never return home by herselv anyway. 

For screws, i should buy from accu. Their website is the best. I want this https://www.accu.co.uk/en/cap-head-screws/152177-SSCF-M2-6-A2-BL, except that i need to double check the size and length and how many I need. 

Robotis has released new dynamixel x (and pro +) motors. Especially the xl2 is interesting, combining 2 motors in 1, perfect for coxa motors. Except, htat then the motor will be movingm not the coxa joint. http://emanual.robotis.com/docs/en/dxl/x/2xl430-w250/

**2019-11-28 08:30 UTC+1 @Markmandsgade**
I was looking at Single Board Compute yesterday, and it looks like nVidia Jetson nano is a really good candidate. It is much cheaper than its predecessors and it runs full ubuntu, with preinstalled ros. It is literally made for robotics. For an accelerometer, 10 axis from adafruit can be plugged directly to i2c connection on the board, see https://www.jetsonhacks.com/2015/04/23/inertial-measurement-unit-imu-part-ii/.  My biggest problem with it is its size. It is quite a bit taller and wider than raspberry pi. And maybe double the price.   

After watching this comparison video, I am leaning towards the raspberry pi 4 for the first version. I am nowhere near using the gpu on the jetson, and it is almost twice the footprint, with the same cpu and ram. 

for camera with lens, rs has this https://www.rs-online.com/designspark/new-raspberry-pi-camera-module-kits-and-lenses

**2019-11-28 00:00 UTC+1 @Markmandsgade**
I cleaned up my dynamixel code, created functions and added usage of the dynamixel controller dxl_write and dxl_read function that makes controlling a dynamixel a one liner, no matter how many bytes the command is. 

I should however, abstract even further, sending joint goal position using ros, with a subscriber listening to a topic, then calling these dynamixel commands, if I am using the real robot, or sending on to gazobo if I am simulating. 

TODO I should be able to figure out the height of the body and the orientation, based on forward kinematics. I know the angle of each leg. If I assume a flat surface, I can fit at surface to the position of the toes, the lowest 3 will be the resting points (more than 3 may fit the fit). Then I can calculate backwards, what hight the body is at, and what angle. So I don't need IMU for now, even though it would be a good way to double check the values (think kalman filter). With this information, I could train the real robot to move its legs in order to orient its body. 

**2019-11-11 21:47 UTC+1 @Markmandsgade**
I should work on the interface between python and the robot/simulation. The more similar these are, the more likely it is that what is learned in simulation can be transferred to the robot. Also, the simulation could be calibrated to the real robot, using structured tests of acceleration etc. 

Additionaly, I noted, that the physical robot should be improved several places. I need a separate access lit, so all structual screws does not need to be removed for access to the electronics. The femurs must be flattened on the inside, such that a better 4-screw connection can be made. On the body, the through holes for mounting the top to the servos should have more plastic, and probably longer screws. 

**2019-04-08 17:36 UTC+2 @Kattesundet**
I basically have 2 goals for May, one is to be able to walk gracefully, and firstly, just move her body gracefully. For this, I need to set up a feedback loop controlling the servos using a neural network. This network is to be trained using reinforcement learning to perform some predefined movements. This has to be trained using gazebo. 
The other thing I would like is for May to be autonomous within my room or within the apartment. Basically, be able to move around, come back to her nest and recharge wirelessly using a Qi. I could add a sort of beakon, maybe ultrasound, for her to follow. That would tie in nicely with my thesis and would be a way for her to go back. Electronically, I would need to hook up the charging system and to actually run on her code on a smartphone connected to the robotis controller. Or actually, I was planning to use the raspberry in between, so the phone can just charge from that. But this would take quite some work on its own, and right now she can't even move around. So I would prefer getting somewhere with that first. I am assuming a flat surface, which should make it feasible. But I am unsure of how I will get it to actually move the way I wan't and not just flail. Maybe some kind of mimmic learning, where the approximate movement I want is telegraphed, like restricting positions to leg up-forward, leg up-center, etc, learning this set, combining these few positions into actually walking, then opening up freedom of movement... 


**2019-02-23 13:13 UTC+1 @home**
I got pycharm to execute ros libraries by starting it directly from the bash terminal (/snap/pycharm-community/current$ ./bin/pycharm.sh), because then it runs in the same environment as roscore. Now I can debug. 

I also decided to use a urdf parser to get the description of the robot and use that to build my robot model. I still sort of want a library to then move this robot, but at least now I have the structure. Next is to take the description of the different joints and actuators and send commands to them. This initiation is a bit different than actually moving, because it tries to control each limb individually, when the goal is to let a nn control all of them with at set point goal. 


**2019-02-22 10:22 UTC+1 @work**
I got ros connected to python! Quite easy in facet, just a publisher script, 5 lines maybe. But because the gazebo simulation uses controllers, all the topics are available for controlling, simply by publishing a std_msgs/float64 to the joint topic. I think I still need to publish more data about the robot state, where it is in the world and if it is moving up or down etc. But basically I could start teaching the robot to walk by sending commands and reading back its position! 


**2019-02-21 21:51 UTC+1 @Home**
I had the problem that pycharm could not import rospy and in the package manager many ros packages were missing. But I could run "import rospy" in a regular terminal, but not pycharm python terminal. The problem was that ros saves python packages in special locations both in the ros installation path and in catkin_ws. I had to add those two manually to the project intrepreter in pytcharm, by first finding them in sys.path in the regular python console:

'/home/lb/catkin_ws/devel/lib/python2.7/dist-packages'
'/opt/ros/kinetic/lib/python2.7/dist-packages',

The solution came from here:
https://askubuntu.com/a/685292/664584


**2018-12-29 11:40 UTC+1 @Childhood Home**
I figure out how to set the initial configuration of the robot. Now I just need to also set the initial jointposition so the robot keeps this pose. P.S. Actually, it seems that it does keep the configuration.

> rosservice call /gazebo/set_model_configuration '{ model_name: "mayday", urdf_param_name: "robot_description", joint_names: [ "right_front_femur_dynamixel_to_left_femur_joint" ], joint_positions: [1.5]}'


**2018-12-29 00:10 UTC+1 @Childhood Home**
The robot simulation and visualization is working! And I have checked in everything, so it should most likely be possible to recreate this. Except that, all the libraries and software that I am using, ros-kinetics, gazebo7 etc.. How can I check that in? Incremental backups? Like taking an aws snapshot. I will use deja-dup to create incremental backups of / on my lacie hard disk. 

In order to run the current progress, run:
> roslaunch mayday_gazebo mayday.launch

Control motors by running
> rosrun rqt_gui rqt_gui
and add a plugin->plot and a plugin->topic->[+]


**2018-12-25 16:35 UTC+1 @Childhood Home**
Got May to walk today, simply cycling through the 4 stances of tri-gait. Showed it to Marius. THe sillicone rubber was worn off the toe tips. It is way too thing and too soft. But the friction is good. 

I want to begin training the body positioning. Simply set a goal position and orientation. How should it handle out of range request? The easy solution is to set cut offs. Or maybe the optimization algorithm will simply learn what its reach is. How do you teach it to differ between standing high and jumping? I guess that is a question for another afsnit. Firstly, I need to get rviz and gazebo to syncronize. Then I need to be able to get and send motor positions to ros. From there, I need to get and control those from python. 


**2018-10-16 10:35 UTC+2 @Work**
Just to be clear. The robot is assembled and stands in the window. It can move, but only hard coded movements. The next thing I want to do, is to make it learn to react to inputs specifying its body positin, x, y, z, roll, pitch and yaw. Not walk. Not yet. I want a RNN to take control position as input and output movements for each actuator. I need this coupled to Gazebo for simulating and training. 

**2018-06-19 09:00 UTC+2 @Work**
I want to order the rest of the legs. It seems that getting a lot out of FabLab is going to be hard. But prototypes yes. But If I am to order 12+12+6+1+1, I want them to be improved

I should ad a piezo vibration sensor to detect taps on the bodycasing. 

I want to redesign the tibia to wrap around the the tibia dynamixel. It will fit better with the general design. Except the body is more like the tibia...

To do:
- Redo all bodyparts. 
    - Design Body as shell, just add mounts for electronics. Or just use velcro. 
    - 
- Buy simplify3D and use sequential option to avoid failed prints when batching. 
- order the correct screws from that website Sebastian told me about. 


**2018-06-18 18:00 UTC+2 @FabLab NV**
Just recovered my dead dynamixel using the u2d2 and RoboPlus manager. Great experience. Real Eazy. Hopefully it will work as flawlessly using linux on the raspberry pi. Now to get all motors connected. A fellow labber told me that you can always keep tweaking, prompting me to just print v1, to actually get v1. I have all the gear. All I need are legs. I Soldered an input cable onto my 6-way splitter for dynamixel communication, and it worked, however, it was a fight! 

Todo:
- Add hot glue or sikaflex to bad solders.
- Define ids of all dynamixels.
- Order Nylon version of legs from print shop.



**2018-05-14 20:09 UTC+2 @FabLab NV**
How do I continue with the robot. I guess I could do the NN. Theat is one of the things that I actually have on my thinkpad, and that I don't need electronics to work on. I do also want to extend the limbs a bit. Just because of aesthetics. But I can always do that. Could I create an extremely simple fake data set? Simply a csv with a few ... The network is a RNN trained by reinforcement learning. No answers. I don't know how it should output. 


**2018-04-27 00:38 UTC+2 @Chilhood Home**
I have put together the complete fusion model with all legs and i have been rendering. I seem to like the light grey color best, although carbon fiber still looks dope.  

I also got the 3 servos moving together, and read the registers, like present position. Using dynamixel workbench in arduino ide, i need to use device 3 for communicationg through opencm485 and use the string and not adddres for the registers. 

![](https://github.com/LasseBoerresen/Mayday/blob/master/media/final_high_standing_carbon.png)

**2018-04-26 13:17 UTC+2 @Home**
Just got the entire silver leg assembled. Much better. It is just so satisfying to screw things together that just fit the first time. Also, the dynamixel xl430 attrap with rotation worked perfectly. Now I just need to buy some more screws in elextra. They have boxes with 2 and 2.5 mm

The electronics does not fit perfectly inside, but I can just destroy some walls. 

![](https://github.com/LasseBoerresen/Mayday/blob/master/media/IMG_20180426_131617.jpg?raw=true)

Got the legs to move, using real arduino ide. I read that opencm ide is discontiued. The problem is, arduino ide does not have the tosser example. Anyway, the xl430 does not work with it :( I will write to support. Otherwise I will implement my own code to send commands as syncwrite 1 2048. or something. There are not that many commands. I just need to translate a ros twist to a dynamixel command. 


To do:
- make coxa holes for big scres 4.5mm in diameter, now they are 3.5, too small.
- Make sides of body a bit more flat, for better coxa range of motion. 
- Embed cables inside femur


**2018-04-25 14:25 UTC+2 @Labitat**
Just soldered opencm9.04 to connect to opencm485. Hopefully I can now move the leg. I have been working a lot the past week, just forgot to log :( I designed the robot body, with room for all electronics and everything. 

![](https://github.com/LasseBoerresen/Mayday/blob/master/media/IMG_20180425_143109.jpg)

To do
- Cut out holes for electronic fastening as well. Dynamixel style
- Flip electronic boards, so they have easy access when opening robot. 
- There should be no inner surfaces in robot. Waste of plastics and makes fitting more difficult. 
- Print power and hdmi plugs in sito. 
- print bigger holes for washers 
- 0.8mm fillet on all body and leg screwholes Fits better with my design style. Also in earholes. Also on Dynamixel cutouts. Just Everywhere!


**2018-04-19 13:45 UTC+2 @home**
Went to 3d printing course sunday, and printed a grey version of the coxa with proper hole dimensions. also updated holes on tibia. I had troubles printing using my slic3r version, but an update worked. It seems from reseach that the underside will always be ugly, but could be better with a complete layer of support to push against. 

Today I found the schematics for the xl430 connecotors. But I still cannot connect using the opencm904 alone. I will try to solder the opencm485. I succeded to connect to xl320 using roboplus, so it is not the connection or the board. 


**2018-04-10 11:10 UTC+2 @home**
Finished drilling out holes in coxi and tibia and assembling the leg. As I suspected, rigid link screws are bigger, 3mm/4mm to be exact. the others are 2/3.5. Also the screws should be longer and of better steel. And Torx. The head get destroyed too easily. 

I learned that the coxa has to be more precisely level, otherwise the coxa servo will not be level. A better precision is gonna be worth gold for holes in the future. 

To do:
- buy torx small screwdrivers! Quality.
- buy connectors for expansion board.


**2018-04-10 11:45 UTC+2 @work**
Finished all leg components for printing, and printed 1 leg. Just needt to drill out holes and print them. Printing on the side is the best for tibia, because of its curvature, otherwise one end will be quite weak. The two other parts can be printed flat. Maybe tibia can be printed with middel arch up, then no end will be completely vaulnerable, and it will not be week around the screw holes. Then it will look better as well. 


**2018-04-09 09:00 UTC+2 @work**
Added ring to detailed area of coxa, gives better transition. Added mounting holes to all elements. 

To do:
- Buy longer 2mm bolts for horns and body, maybe not 2mm for body, for stronger connections
- Cut out holes for bolts in cox, femur and tibia using proper cut, not chamfer, it is not perpendicular to hole. 


**2018-04-06 15:15 UTC+2 @work**
Got  my 3 new XL-430-w250T dynamixels, and they seem legit!  Cables a bit too long for my use, should order som shorter ones. Or make the Tibia longer. Turns out I shoud remember the 4 screwholes on the femur. I need to center the hole such that the entire horn is covered and screwable. I don't want to have the femur cover the volume of the horn, it compromises the convexity of the part, making it harder to make in carbon fiber. The femur should be printed flat side down, for better adhesion and prettier outward facing side. I like the printing pattern it gets. 

I really want to just order the rest of the motors. I will test them first, but Having an entire robot is a big motivation for me, even though It wont be able to move. I should probably order a spare as well. 

How should I design the thorax? I want it to have vision like the robugtix. To begin with the raspberry pi camera. But what should the shape be? Maybe I should just mess around with a t-spline box. Could Be printed in two halves, does not have to be flat plates. I am thinking something like a-pod, with platforms for each servo. Maybe the spine ridge like on the Tibia. 

I can use the color swap feature in slicer, to pause the print and insert nuts for stonger joints. Or may use magnets for something. I could 


To do:
- Order the rest of the servos. Order 1 more xl-320 for the head. 
- Assemble leg with joints in fusion
- Model Thorax with two halves, for covering the electronics
    - Design in eye and earholes. Maybe earholes like a black hole. 
- Femur should be a bit narrower, so it does not hit the wide tibia when rotating. 
- Only notch the holes for mounting, drill them later using actual drill. 
    - Or, actually, inset the mounting holes, so screws are less visible. Maybe paint screws.
    - Mounting holes can optionally be covered with at small printed cover. 



**2018-04-03 01:00 UTC+2 @home**
Finally got back to modelling in fusion just in the last evening of the easter holiday. Redesigned the tibia to be more friendly and without wings. The missing wings makes it more narrow, but the symmetric femurs is a win. Now I need to reconfigure the joits for the leg assembly, because it mounts directly to the dynamixel now. With screws trough the face i guess. In the future, those screwholes could be plugged with a 3d printed cover. 

Also, finally dynamixel workbench 2.x was downloadable from apt-get. 


**2018-03-10 17:48 UTC+1 @home**
Finished simple box urdf, and it can be visualized in RVIZ. Now I need to add transmissions in order to simulate in gazebo.


**2018-03-01 15:38 UTC+1 @work**
I tried debugging urdf_sim_turtorial R2D2, but it still behaves slowly like a feather. Now I am building my own hexapod urdf model. Testing it early. I am thinking, for the sake of rnn training for walking simulation, as few elements as possible is desireable, but having motors is probably good, given it changes weight distribution significantly. 

I should take robot vacation 9 days  before may. Maybe order a 3d-printer beforehand. Order servos. All 18? 18*350 = 6300dkk. Printer = 6000. RPi 3B = 250. CM485 = 300. Bolts. 3 cell battery = 11.1V.




**2018-03-01 15:38 UTC+1 @work**
Researched opencat yesterday, but was not particularly impressed. Some good comparison though. Found Aracna, https://www.youtube.com/watch?v=cIa00q6keXI, beautiful fully 3d printed design, joints and all, just not much range of motion, and the lever design is limited, however, so are human limbs, I cannot bend my knee or arm more than +- 60 deg. But I again decided to go for simple, mechanically and kinetically, with motors in the joints. I also found TITAN-XIII : Sprawling-type Quadruped Robot https://www.youtube.com/watch?v=xuSAidTF5Jk, with very fast dual spectra tendons and carbon fiber tube legs. 


**2018-02-28 00:00 UTC+1 @armchair**
Followed ros tf add transform tutorial. Went in to debug the code, because the turtle was behaving weirdly, because the transform message was also weird. Turns out it was because I was sending both the static and the dynamic transform simultaneously. At least I got my hands dirty, and learned much more as a consequence. 

And now I just finished the tf2 tutorials, including past transforms and quaternions, even though I still don't get how they work, but at least I understand that multiplying quartenions rotates from source to target. And they can be calculated from RPY values. 

Todo:
- Start ROS urdf tutorials for setting up Mayday! http://wiki.ros.org/urdf/Tutorials


**2018-02-26 16:43 UTC+1 @work**
Yesterday I got the gazebo lazerscanner tutorial to work, creating a world.sdf, defining a model with sensors and api for ros, so the speed of the rotational joint could be controlled externally. Basically, this could be used to control an entire robot, however, using a ros urdf and converting it to a sdf is probably better. Therefore, I continued with the ros tutorials for gazebo, but these referenced the ros toturials themselves, which in turn had the tf(transform frame) tutorials as prerequisites. Thus i began there, but was too tired to get much out of it. I researched a bit about quarternions, which tf2 uses, but I still do not entirely grasp how they are used for 3d rotation. Neither why a R4 vector is needed, not just at R3. It is something about rotating around a 3d vector. 


**2018-02-23 17:22 UTC+1 @home**
What is the goal? Up high it is to satisfy a need. Just below, it is to navigate to a desired location, either nest or person or exploratory point. From that goal point, a trajectory is planned, with intermediate goal points in space-time, defining a movement speed. All this is for the body. For May as a whole. It results in changing body movement speed goals, both xy and psi. Those high level body goals must then be translated to feet movements. Thus the main input is delta_x_goal, delta_y_goal, delta_psi_goal. Does it need the current delta_x, delta_y and delta_psi? It needs to know what the state is. In the case of arcade game, the current state was unavoidable. It was part of the features. Inputs should help to take decisions for what to do. Where to move each foot. That depends on the current body position. What if an external force changes the speed. How to react to someone pushing the robot sideways. That is more of a global trajectory planning problem. May needs to realize something has changed. In basic mode, she treads blindly. She knows her phi and theta body orientation, because of gravity, but psi and xyz are more difficult. Sure, we have compass. She has gyroscope and accelerometer, so if something happens, she knows, but how is she to react? she needs current state as input, because not only internal actions change the state, also external forces could apply. It is not just a static translation from start pose to goal pose, but active time-space planning. 

Leg joint positions translate directly to foot position, so maybe it should just plan joint twists? It should know joint torque usage, current joint speed. If this is suddenly different than expected, it should react. But how? Imagine walking blindly. You feel a greater torque in one leg, for a given goal foot position, probably something is obstructing you movement, thus stop moving. Reeavluate you world map. 

How does it plan its entire body, legs and all? With classic planning, each joint is planned together, with a RRT collision map path

What are the input and outputs of NN for foot trajectory planning? 

RNN input:
- current body pose
- current foot positions 
- current torque in joints
- goal body twist x, y, psi
- goal body pose x, y, z, phi, theta, psi
- goal foot poses, relative to body, e.g. leg_2 +30 mm y

RNN output:
- joint twist


**2018-02-23 17:22 UTC+1 @work**
Foot position trajectory should be optimized also for accuracy, speed, and overshoot. It should reach it's position, but do so with a certain speed. Not necessarily zero, the ground can take a beating, and so can the limbs, but how hard to hit depends on how softly to maneuver. 

If motion planning includes both relative and absolute xyztpr, it could technically jump and crouch. Body relative to world, legs relative to body. But how does it plan location of bodyparts? As relative to body? What if it was to step over a box. Does it move body up relatively... I guess there is not really a relative z for body. It is more of a preferred z. A home-height. 

Todo:
- Train RNN foot trajectory planning given optimization goals. It should plan in time-space domain, but optimize for certain criteria (speed, energy, gentleness). It should trains against motor constraints of speed and torque. Against real inertias. 


**2018-02-23 10:11 UTC+1 @work**
I learned that cm904 cannot communicate faster than 1MBaud. openCR goes upto 4.5. Only USB2Dynamixel goes higher, but needs a separate power source. I don't need to optimize communication speed rigth now though. I do need the right controller and the right cables to interface with xl430 though. Still unsure. I think i need the 485 expansion board, but my servos are only ttl. Can't I just get the right molex connectors?

Went through dynamixel_workbench position_controller tutorial, all there was was a launch file with communication/movement parameters. Positions were published to a ros service, with unit, id and value, e.g 'rad 5 0.4'. Dynamixel information was read from a topic, temperature, position, speed, torque. I do feel like this is not particularly efficient. Like, I would rather query for specific things myself, at a specific sample rate. It seems the dynamixel-SDK is more reliable in itself. Just create a ros service for control and topic for my info. Create connection function with ping etc. I want to train natural movement of a limb to a position. Feedback comes from simulation, with truth values of final position and values for torque based on inertia collisions. Then I want to train walking/moving body in XYZ and PhiThetaRho. I am thinking to have input as leg endeffector goal_position, goal speed

Legs could be trained not to move into each other, by training them together, and giving penalties for collisions. They should be able to feel the resistance in torque as a bad thing. 

Hmm. Giving goal position for body. in xy  is not really possible. Maybe a speed goal is better. Getting it to naturally step forward will be difficult. It depends on how far away the final goal is. If it is within reach, just lean forward. If it is far away, don't lean, rather just start walking. A separate logic should determine the action. Leaning or walking. The highest level goal is one of satisfying needs, e.g. hunger. To satisfy hunger, move to charging station. To move there, follow a path. I the path is long, start walking. But when should it turn around, and when should it just back up? Well, I guess it depends on whether it needs to see. If it remembers its surroundings and probability of collision with unknown objects is low, just move backwards, otherwise, re-SLAM.  

To learn how to walk, give as input body z-goal. Assuming flat floor for now. I need simulation to train what happens when foot hits the floor. With obstacles to move over, i.e. given a 3d map of surroundings, it should plan where to place the foot. Then it should actually move the foot. But planning position of each foot IS walking. That the foot moves is a separate problem. It could map the ground based on footholds, because it knows where it is and where its limbs are and when they touch the ground. But to begin with, it is a matter of planning foot positions. Inverse kinematics of each leg is simple, there is only one joint option for each goal position. If foot planning is trajectory based, leg planning is non-existing. It should just move directly between each foot position. Collision could be avoided in the 6-dimensional space of foot position. 

But how should those foot positions be planned for walking? By training in simulation with different goal body speeds and z-positions? Is foot position relative to the body? Or is it relative to world? Or both? But will it learn correctly? Or will it just flail its limbs. 

Todo:
- Try to teach RNN to control leg to move to position, simply using homegrown kinetic model. Maybe with homegrown dynamic model, with inertia.
- 


**2018-02-19 22:00 UTC+1 @home**
I installed raspberian on my RPi. Tried hard to scrape data from oreo website, but they use javascript, so i would need a real browser. I also tried connecting ethernet from my windows laptop, but without success. Maybe i should have restarted my pc. But I think the idea is not even good anymore. A physical box with light. 


**2018-02-16 10:05 UTC+1**
Just showed my robot at work, did a render. I have the feeling it is too aggressive. Maybe I should round off the dorsal fin, round the toe for polyurethane pad. Remove spine? I like how femur and tibian fits together, both curve and bracket, Maybe I can make it even more apparent. And the glossy carbon fiber is too bling bling. It will be matte plastic for now. But what colour? Red? I always liked charcoal black. 

Todo:
- Do inertia calculation to evaluate body/limb size. It might be too big for now. 
- Model head with 3 servos. 
- Add axi, render in more dynamic configuration, thing "twisted curius pose"

Note:
- Strength on a beam, bending either y or x, does not matter for 3d prints, the bending stress is still along the filament lines. 
- XM430-250 is fastest and stronges for the money (see trossen robotics chart), not as efficient as XH, won't last as long. 


**2018-02-16 10:05 UTC+1**
Spent last night at FabLab NV, tweaking the leg design. Ended up with an assebled leg, with mockup body. I added u-indentation in tibia, for mounting on xm430, though I do not need it for xl430, i should remove it again, for strength in the plastic. I ended up with using mirrored I-type design for femur and coxa. Transversal rigidity should be fine when bolted to xl43. though mostly only two mount holes are used, 3 would be better, but with close surface contact on each side of the mounting holes  and suffucient bolt tension, warp should be negligible. 

Todo:
- Align femur servo parametrically in height with coxa servo. 
- Add 'axis' to each component thought z-origin. 
- Angle front and hind legs more out to side. 
- Do body as sandwich design. 

Idea:
- fiberglass components are end level design features. To begin with, prusa pla printing is fine, then 3d print huset finer print in nylon or something. Perfect design by prototyping first. 


**2018-02-15 10:25 UTC+1**
Spent all evening and all night until 04:00 modelling the tibia and femur. A tutorial on youtube showed me that holding alt in sculpt environment extrudes a profile, making it much more obvious how to sculpt complex shapes using rectangular faces. I am still not really happy with the tibia. It is too complex maybe. And the femur, I need to rework it. Maybe a more simple curve. Maybe not having the center line. Maybe each bracket should not be height-symmetrical, but give a more shell like appearance. Maybe I should revisit the flat-end design, piston looking, bolted to bottom of dynamixel. I want concealment ...

Idea:
- Flatten the inside of the tibia bracket. 
- I should model the femur straight up, then bend the center outwards. Keeping cardinal directions in sculpt mode is quite important, for manipulating precisely. 

Todo:
- Write summary of development log


**2018-02-14 22:16 UTC+1**
I just talked to dad. He helped me be more certain about structural strength. 

Idea:
- Vary material thickness depending on required strength. Yes, my profile is wider than tall, when I need the opposite, but aesthetics makes me want to have it wide. So I just decrease the material thickness in the sides. 
- Fill inside with polyurethane foam, closed cells for stiffness. 
- Adding fiber glass tape or single strand weaving on the outerside solves the mould shell assembling problem, but it will increase the size of shape. 
- Use foam tips for feet, to keep weight down, but still dampen sound and maximize friction.    


**2018-02-14 14:15 UTC+1**
I Have a hard time not thinking about fiber constructing tibia and femur. I should consult dad. I am wondering how strength works. Is a cylindrical shell the strongest in x-y bending? Should it be wider if I only care about y bending? What does sandwiching do? Do I need a lattice inside? To keep surfaces from deforming? What I am saying, is that I would have a taller, rather than wide leg, to not bend in y axis. I want the surface look though. Anyway, the tibia never breaks. Coxa takes the biggest strain. Or does it? It needs to move the biggest inertia when accelerating the leg. Or when applying force to the leg. I am a bit unsure. I should draw the force diagram. 

I still want to 3d print the prototypes. I have to try the ones at fablab. Just to practise, see what I want to buy. If I wan't to buy. I could test on fablab, then send final version to 3dHubs or 3dprinthuset. I am wondering how to best do fiberglass tibia, to get a smooth surface finish, it should have a negative mould, one for underside with downward wings, one for topside, each convex for removal. But how are they seamlessly combined? How do we make zoom8s? 

Last night I researched difference between fiberglass, carbon fiber and kevlar. Basically carbon has 4 times stiffness/weight, but not much more strength. Carbon is also 7 times as expensive as glass E. Glass S is better, but more expensive than carbon. Kevlar is strong, light and also stretches, meaning it is tough, the area under the stress/strain curve is bigger than carbon, because carbon does not stretch, it just breaks. But Kevlar cannot handle compression, the fibers buckle, so it is not good for construction. 

Do I even wan't stiffness in the limbs? Don't I more want strength. I do not care much if they move a bit. 


**2018-02-12 23:30 UTC+1**
I have been messing with Fusion 360 sculpture sinc 1800. I finally got the form I want. That bony structure. Firs step was to undestand that a speheres points needed to be welded. Thereafter that the shape is simply defined by its points. Or is it. Scaling edges gives special curvature. Getting an edge on the edge of the "wings", kept it the right shape. I like the spine on both sides. Gives it a stronger look. But a flat underside could be nice too. A simpler look. 

Idea:
- Built tibia bracket into wings of dorsal part. But should it go out, then in then down, or simply out down? How should those edges exist in the sculpt? I guess I should add extra, not start with symmetric ones all over the sphere. 


**2018-02-12 09:20 UTC+1**
I messed around with Fusion, watched tutorials for sculpt (Designing the Fusion F logo and a hose handle), extruding my tibia, trying to loft it, with ok results, but loft seems rather linear. I could design a curve, perpendicular, for the sweeep to follow. I don't know how to make it taper into a soft point though. Maybe in the patch environment. Using scupture mode, could make sense, since the design is mostly 
for aesthetic purpose. However, I find it hard to get it to do what I want, at least by using the built in shapes, like a cylinder or a box. Maybe I need the faces. Or maybe I should use the points more. Move them to where I want them. By defining intermediary points, that should not move, like the curve at the bottom of the Fusion F, I could get the curves I want. As they say, KISS, if I want a curve at a point, use a single edge. Each edge can actually be configured in terms of sharpness like a spline point. One important feature as well, is the ability co combine shapes. If I design an organic tibia, I can cut the rotational Cylinder from it. And add the mount bracket. The mount bracket should look organic as well. At least in the way it connects to the tibia. Use fillet to get that seam smooth. 

Idea:
- Make tibia hollow, or with hollow tube, for connecting feet sensors. Power could come from dynamixels. Data could be TTL/R485, but this is overcomplicating it at firs. Simply running two wires to the cm904 is not so bad. 
- Yes it is as hexapod, but it is also a quadropod with two manipulators. 

I should just go ahead and order my 3 motors. I want to print to them. I want to code to them. I need extra cables and different connectors on cm9.04. 


**2018-02-11 15:30 UTC+1**
I spent a long time on the markforged blog, they have great articles about 3d printing. Especially one bout head set thread inserts or embedded nuts. Not really something for now, but maybe I can request it through 3dhubs. 

Idea:
- Cast cat polyurethane(known from skate wheels) on tibia tips, to get great grib and not sound. Could be "overprinted", that is printed around a part placed in the printer.   


**2018-02-11 13:15 UTC+1**
Drawing the tibia, wanting to mount 'around' the servo, however, I will keep it simple for now. Found mounting diagrams, how to screw into dynamixel x430 here: http://www.robotis.us/x-series/. Basically all holes on outer side and servo horns are threaded. Still not sure about XL430 servo horn. Problems with CFF printing 3mm minimum, it is ok for servo horn fork (ring would probably be stronger, but harder to mount), but what about screw holes then. If they are not printed, but simply drilled, yes the strengths of fibres will be compromized, but not much, and the entire piece will be much stronger itself. 


**2018-02-11 13:00 UTC+1**
Yesterday I spent the morning researching MIT cheeta and BostonDynamics SpotMini, both electric and very quiet, BD used to be hydrolic and very energy inefficient. Reading about these made me wanting to do a tendon design to reduce limb moment of energtia. Also made me want to use wide gap radius brushless motors, for greater torque density(see MIT cheeta article). However, I should keep everyting simple(and cheap) in the 1.0 prototyping phase. 

Today, I researched CFRP CFF from Markforged performance comparisons and concluded that there is no real alternative. I still haven't found a good comparison with actual handmade epoxy carbon fiber parts, but using them is not an option anyway. At least not for detailed parts. Maybe using 3d printed molds, creating carbon fiber and epoxy at dads place. But this is so much more complicated and time consuming. Good 'bonding' experience thought :P. Learned good fundamentals from https://markforged.com/high-strength-3d-printing-how-to-use-isotropic-fill-part-2/ both part 1 and 2. About how Marforged Eiger software creates isortropic layers each 45 degrees apart. And how using a sandwich contstruction with honeycomb filler material can be the optimal weight to strenght aproach, similar to an I-beam. Also, I learned why an I-beam is the strongest profile against bending, relative to weight, using a single material construction, such as steel or plastic. CFF parts have design constraints. 3mm thickness, if fiber is to be laid out, 0.8mm details of plastic. Fiber is placed layerwise, so whic direction is z-direction should be designed-in.  

Idea:
- Print in transluscent, to visualize carbon fibers. Counter argument, print i onyx for strenth and that cool mat black finish.  

Question:
- How does strength work i different axis of CFF construnctions? Using sandwich, you do get high stiffness on the z-axis. What about the other axi?


**2018-02-09 23:00 UTC+1**
I researched the MIT cheeta, found a great paper, but I need to buy it to read it. It is on mechanical design principles for the cheeta robot, which is all about energy optimization. A big energy water was limb inertia, thus they removed the wrist motor, simply coupled tibian and foot bone, with a flexible tendon, essentially a spring. Maybe a spring in the foot would be a good Idea?. And they added coaxial motors for hip and knee motors, with a stiff tendon to move kneejoint from the hip joint position, getting very low weight limbs. 

I also reserched continus fiber fillament 3d printing from markforged, with is the real deal. They Print compoisit parts, and sell printers, with print services available in germany. Dope. Combination of nylon and actual carbon fiber. 10 time the strength and stiffness. at least. 

Idea:
- Tendon driven tibia, use tibia dosal spike, use coaxial servos at tarsus.  
- Tendon spring in foot. 
- Use embedded Nuts in 3d printing cavities, to screw into directly.
- print using 3dhub carbon fiber service in germany. Or Do titanium in Teknologisk institut.
- User hex structure inside features to reduce weight. 


**2018-02-09 10:00 UTC+1**
Started 3d drawing yesterday. cm9.04 and base plate. Spent most time just figureing out Fusion 360. Had problems with the hole tool and sketching, but figured it out. I decided to do the two level thorax design, with flat  plates. Simply for simplicty. Stiffness should be good, since the pillars are bolted dynamixels. Should just be plastic. I do want some 3d shape ideally though. I wan't to just build simple blocky legs, to get the general assembly. Then each part can be modified, optimized. I want the servos to be encapsulated. I wan't the femur and tibian both to be 2->1, for a more organic look and for weight optimization of the tibia, not having to move itself. The Tibia can be extremely light weight and accelerate inprohibited. The downside is that I cannot do the exteded shield like design of Dimitri. I can, with the extension design, however, with top spike, 180 is the maximum, so L movements of the leg will be impossible, but who needs it. Hum,am legs cand to more than 180 either. I want the bone-like membrane shield extrusions on the legs. African shield like. 


**2018-02-07 10:15 UTC+1**
Researched SoC boards yesterday, rediscovered nVidia Jetson TX2, but it is 500 USD, and need extensive ports as well. Then I found Intel Joule, a very powerful RPi.

I decided to move from Lumos to Mayday. My head is on hexapods. Instead of a lamp, just do the first leg! I will still use the cheap servos to test, even build the entire robot. They will break, not the expensive ones. When the robot has been field tested, then I can add the good servos. I can still test movements, especially with touch sensor on the foot. see if it can step until it has a certain torque or foot preassure. I want to draw the robot in 3d, to work on the design, and to have it in rvis and gazebo. Also OpenCM IDE has a new releasse https://github.com/ROBOTIS-GIT/OpenCM9.04/releases/tag/1.1.0

Todo: 
- Draw robot in 3d
- install new OpenCM on ubuntu


**2018-02-05 22:53 UTC+1**
Initial commit of development log. Worked 4 hours at FLNV today. Bricked scapula servo. RIP. Probably by using ax18 control table. Installed Moveit Prerequisites from http://moveit.ros.org/install/source/ in catkin_ws. Movit seems to be good for creating twist topics, setting goal poses and joint goals. It does the whole motion planning aswell. Using dxlTosser on openCM9.04, I successfully connected a dynamixel to single_manager. By updating XL_320.device in kinetic/shara/dynamixel_workbench_toolbox, I was able to also control it to a big degree. Some specific features might be missing, such as PID, could not guess their key binding. Tried to recover bricked dynamixel using roboplus on windows, but it could not find the device. RIP. However, it works even better than dynamixel_workbench single manager, all features for xl-320 works. Even PID. Should keep I under 50, because here it oscillates. Small P is funny though, since it kindof acts as an overshoot and feather thing. Must still wait for the next workbench release for proper XL-320 support. I don't know why all the code for workbench is not found on github. device files e.g. 

Todo:
- I should follow dynamixel workbench controller tutorials next, to actually use python to interact with my dynamixels.
- Do python commands for controlling PR2  in rvis. 