**2018-02-11 15:30** I spent a long time on the markforged blog, they have great articles about 3d printing. Especially one bout head set thread inserts or embedded nuts. Not really something for now, but maybe I can request it through 3dhubs. 

Idea:
- Cast cat polyurethane(known from skate wheels) on tibia tips, to get great grib and not sound. Could be "overprinted", that is printed around a part placed in the printer.   

**2018-02-11 13:15** Drawing the tibia, wanting to mount 'around' the servo, however, I will keep it simple for now. Found mounting diagrams, how to screw into dynamixel x430 here: http://www.robotis.us/x-series/. Basically all holes on outer side and servo horns are threaded. Still not sure about XL430 servo horn. Problems with CFF printing 3mm minimum, it is ok for servo horn fork (ring would probably be stronger, but harder to mount), but what about screw holes then. If they are not printed, but simply drilled, yes the strengths of fibres will be compromized, but not much, and the entire piece will be much stronger itself. 


**2018-02-11 13:00** Yesterday I spent the morning researching MIT cheeta and BostonDynamics SpotMini, both electric and very quiet, BD used to be hydrolic and very energy inefficient. Reading about these made me wanting to do a tendon design to reduce limb moment of energtia. Also made me want to use wide gap radius brushless motors, for greater torque density(see MIT cheeta article). However, I should keep everyting simple(and cheap) in the 1.0 prototyping phase. 

Today, I researched CFRP CFF from Markforged performance comparisons and concluded that there is no real alternative. I still haven't found a good comparison with actual handmade epoxy carbon fiber parts, but using them is not an option anyway. At least not for detailed parts. Maybe using 3d printed molds, creating carbon fiber and epoxy at dads place. But this is so much more complicated and time consuming. Good 'bonding' experience thought :P. Learned good fundamentals from https://markforged.com/high-strength-3d-printing-how-to-use-isotropic-fill-part-2/ both part 1 and 2. About how Marforged Eiger software creates isortropic layers each 45 degrees apart. And how using a sandwich contstruction with honeycomb filler material can be the optimal weight to strenght aproach, similar to an I-beam. Also, I learned why an I-beam is the strongest profile against bending, relative to weight, using a single material construction, such as steel or plastic. CFF parts have design constraints. 3mm thickness, if fiber is to be laid out, 0.8mm details of plastic. Fiber is placed layerwise, so whic direction is z-direction should be designed-in.  

Idea:
- Print in transluscent, to visualize carbon fibers. Counter argument, print i onyx for strenth and that cool mat black finish.  

Question:
- How does strength work i different axis of CFF construnctions? Using sandwich, you do get high stiffness on the z-axis. What about the other axi?


**2018-02-09 23:00** I researched the MIT cheeta, found a great paper, but I need to buy it to read it. It is on mechanical design principles for the cheeta robot, which is all about energy optimization. A big energy water was limb inertia, thus they removed the wrist motor, simply coupled tibian and foot bone, with a flexible tendon, essentially a spring. Maybe a spring in the foot would be a good Idea?. And they added coaxial motors for hip and knee motors, with a stiff tendon to move kneejoint from the hip joint position, getting very low weight limbs. 

I also reserched continus fiber fillament 3d printing from markforged, with is the real deal. They Print compoisit parts, and sell printers, with print services available in germany. Dope. Combination of nylon and actual carbon fiber. 10 time the strength and stiffness. at least. 

Idea:
- Tendon driven tibia, use tibia dosal spike, use coaxial servos at tarsus.  
- Tendon spring in foot. 
- Use embedded Nuts in 3d printing cavities, to screw into directly.
- print using 3dhub carbon fiber service in germany. Or Do titanium in Teknologisk institut.
- User hex structure inside features to reduce weight. 


**2018-02-09 10:00** Started 3d drawing yesterday. cm9.04 and base plate. Spent most time just figureing out Fusion 360. Had problems with the hole tool and sketching, but figured it out. I decided to do the two level thorax design, with flat  plates. Simply for simplicty. Stiffness should be good, since the pillars are bolted dynamixels. Should just be plastic. I do want some 3d shape ideally though. I wan't to just build simple blocky legs, to get the general assembly. Then each part can be modified, optimized. I want the servos to be encapsulated. I wan't the femur and tibian both to be 2->1, for a more organic look and for weight optimization of the tibia, not having to move itself. The Tibia can be extremely light weight and accelerate inprohibited. The downside is that I cannot do the exteded shield like design of Dimitri. I can, with the extension design, however, with top spike, 180 is the maximum, so L movements of the leg will be impossible, but who needs it. Hum,am legs cand to more than 180 either. I want the bone-like membrane shield extrusions on the legs. African shield like. 


**2018-02-07 10:15** Researched SoC boards yesterday, rediscovered nVidia Jetson TX2, but it is 500 USD, and need extensive ports as well. Then I found Intel Joule, a very powerful RPi.

I decided to move from Lumos to Mayday. My head is on hexapods. Instead of a lamp, just do the first leg! I will still use the cheap servos to test, even build the entire robot. They will break, not the expensive ones. When the robot has been field tested, then I can add the good servos. I can still test movements, especially with touch sensor on the foot. see if it can step until it has a certain torque or foot preassure. I want to draw the robot in 3d, to work on the design, and to have it in rvis and gazebo. Also OpenCM IDE has a new releasse https://github.com/ROBOTIS-GIT/OpenCM9.04/releases/tag/1.1.0

Todo: 
- Draw robot in 3d
- install new OpenCM on ubuntu


**2018-02-05 22:53** Initial commit of development log. Worked 4 hours at FLNV today. Bricked scapula servo. RIP. Probably by using ax18 control table. Installed Moveit Prerequisites from http://moveit.ros.org/install/source/ in catkin_ws. Movit seems to be good for creating twist topics, setting goal poses and joint goals. It does the whole motion planning aswell. Using dxlTosser on openCM9.04, I successfully connected a dynamixel to single_manager. By updating XL_320.device in kinetic/shara/dynamixel_workbench_toolbox, I was able to also control it to a big degree. Some specific features might be missing, such as PID, could not guess their key binding. Tried to recover bricked dynamixel using roboplus on windows, but it could not find the device. RIP. However, it works even better than dynamixel_workbench single manager, all features for xl-320 works. Even PID. Should keep I under 50, because here it oscillates. Small P is funny though, since it kindof acts as an overshoot and feather thing. Must still wait for the next workbench release for proper XL-320 support. I don't know why all the code for workbench is not found on github. device files e.g. 

Todo:
- I should follow dynamixel workbench controller tutorials next, to actually use python to interact with my dynamixels.
- Do python commands for controlling PR2  in rvis. 