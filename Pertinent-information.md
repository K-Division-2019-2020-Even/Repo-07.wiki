## **NEED STATEMENT**

Lizards, snakes, spiders which live in arid sandy areas protect themselves from predators by digging themselves in sand. A insects and reptile museum wishes to mimic this action through a robot.

BIOMIMETICS:

Biomimetic refers to human-made processes, substances, devices, or systems that imitate nature.

The art and science of designing and building biomimetic apparatus is also known as biomimicry because they mimic biological systems. The field is of special interest to researchers in [nanotechnology](https://whatis.techtarget.com/definition/nanotechnology-molecular-manufacturing), [robotics](https://whatis.techtarget.com/definition/robotics), artificial intelligence ([AI](https://searchenterpriseai.techtarget.com/definition/AI-Artificial-Intelligence)), the medical industry, and the military.

Some biomimetic processes have been in use for years. An example is the artificial synthesis of certain vitamins and antibiotics. More recently, biomimetics have been suggested as applicable in the design of [machine vision](https://searchenterpriseai.techtarget.com/definition/machine-vision-computer-vision) systems, machine hearing systems, signal amplifiers, navigational systems, and data converters. A [neural network](https://searchenterpriseai.techtarget.com/definition/neural-network) is a biomimetic system that works by making associations and educated guesses, and that can learn from its own mistakes; an [android](https://searchenterpriseai.techtarget.com/definition/android-humanoid-robot) is a humanoid robot designed to have the same basic form and [kinetic](https://whatis.techtarget.com/definition/kinetic-energy) abilities as a human. One such type of biomimicry is land dwelling.

**EXISTING SOLUTIONS**

### 1.Spider quadruped robot



![](https://oscarliang.com/ctt/uploads/2013/03/IMAG0650.jpg)




Legged robots are great!  They can handle terrain better than their wheeled counterparts and move in varied and animalistic ways. However, this makes legged robots more complicated, and less accessible to many makers.

Let&#39;s get a four-legged robot (also known as a quadruped) walking. I will take you through a common walk style (called gait) and show you how to program it on an Arduino.



 **A Word on Quadrupeds**

You will find quadrupeds abundant in nature, because four legs allow for passive stability, or the ability to stay standing without actively adjusting position. The same is true of robots. A four-legged robot is cheaper and simpler than a robot with more legs, yet it can still achieve stability.

**Passive vs. Active Stability**

A chair is passively stable, because it does not need any control or adjustment to stay upright. A standing human is actively stable because your body requires constant position control to stay standing.

When a quadruped is standing on four legs it is passively stable. When walking, it has options. It can maintain passive stability while walking by keeping three legs on the ground, and reaching out with the fourth. It also can give up passive stability and use active stability to move faster (albeit less smoothly). These two types of walking gaits are called the creep and the trot. I am going to show you how the creep gait works.

**Creep Gait**

The creep gait is the easiest walking gait to use. The robot keeps three feet on the ground, and keeps its center of gravity (CoG) inside the triangle formed by those three feet. If the CoG goes outside this triangle for too long, it will fall over

Simple enough. The problem is how to maintain this stability while walking. It is a simple type of passively stable creep gait.

Break Down Creep Gait

  1.  This is the starting position, with two legs extended out on one side, and the other two legs pulled inward.

**2.**  The top-right leg lifts up and reaches out, far ahead of the robot.

**3.**  All the legs shift backward, moving the body forward.

**4.**  The back-left leg lifts and steps forward alongside the body. This position is the mirror image of the starting position.

**5.**  The top-left leg lifts and reaches out, far ahead of the robot.

**6.**  Again, all the legs shift backward, moving the body forward.

**7.**  The back-right leg lifts and steps back into the body, bringing us back to the starting position.

Notice that at all times, the triangle formed by the legs on the ground contains the CoG. This is the essence of the creep gait.

When we look at this pattern, we can see it is essentially two sets of mirrored movements. Step, step and shift, followed by another step, step and shift on the other side.

Components and supplies

1. Arduino Mega 2560 &amp; Genuino Mega 2560
2. SG90 Micro-servo motor
3. Spark Fun Ultrasonic sensor- HC-SR04
4. 5mm LED: Red
5. 5mm LED: Green
6. LED: Blue
7. Male Header 40 position 1 Row(0.1&quot;)
8. Custom PCB







### 2.Mudskipper bot


![](https://tse2.mm.bing.net/th?id=OIP.xPUzrct2yUKZjGe1Qk9Y3AHaEc&pid=Api&P=0&w=289&h=174)



A simplified robot with two green front limbs shows off its ability to move along a treacherous granular surface without slipping backward or digging itself into a pit. The secret: smart use of a big(white) tail. The tail-assisted gait may help explain how vertebrates could cope with slippery slopes.

The African mudskipper observations of the mudskipper helped the scientists to create the new invention. This was called as the Muddy Bot which can wriggles over sand using limbs that resemble a mudskipper&#39;s powerful fins and tails.

The muddy Bot was created with some special abilities. The researchers found that the fins are used in walking is an effective way for the mudskipper and Muddy Bot to scooch across flat surfaces, an undulating push from a tail is helpful for ascending sandy slopes.

A muscular tail in the earliest land animals may have played a more important role in their locomotion than previously thought.

With the new innovation, humans are more likely dependable to the technology. Many researchers said that everyday new technology was born and one of this is the innovative muddy Bot that can survive through the help of their limbs adapted to the new challenges of supporting and propelling their body weight over rocks, mud and sand.

According to the co-author Richard Blob, a professor of biological sciences at Clemson University in South Carolina said in a statement that the role of the tail in land locomotion — largely overlooked until now — may have been an important factor as animals transitioned to life out of water, an existing feature that helped to propel them into their strange, new habitat.

The muddy Bot mudskipper invention was proved that can Mimics Ancient Land Animals&#39; First &#39;Steps. It uses the locomotion principles of the mudskipper to move through a trackway filled with granular material.



### 3.Crawling Arduino  Robot


![](https://tse3.mm.bing.net/th?id=OIP.uZZ4dZxLbKYgd7HNzLlqXQHaE7&pid=Api&P=0&w=237&h=159)



Components and sub components

1. Little arm MG90s servo
2. Little bots control board
3. Little arm HC-06 Bluetooth
4. Little arm HC-SR04 Ultrasonic sensor
5. Little arm-3D printing filament
6. Arduino Nano R3

  
 Walking

Walking robots are generally pretty complex. They generally require a lot of calibration, precision, and special programming to operate effectively. When we decided to build a walking robot we knew that it couldn&#39;t be a traditional system. We needed something that was easy and rugged enough for kids to build while still being interesting enough for hobbyists at higher levels.

We took a little inspiration from mudskippers and the first animals to crawl out of the ocean. We knew that it would be a belly-dragger, and that is where the similarity ended.

The LittleBot uses its two front legs to drag itself along. This gives it many of the capabilities of walking robots, such as traversing difficult terrains, while not having the downsides (falling over when a program is bad). This lets new roboticists experiment with code without having to worry about damaging the robot as much.

Easy to Build

- Largely Snap Together Constuction (The kit only has 12 screws)

- Arduino Based

- 3D Printed

Since we simplified how the walking was to be done we were able to use many of the standards we created with our previous kits.

The Legs themselves only have 8 screws (4 apiece), and since we design for 3D printing a large majority of makers and schools can build the kits from scratch without a great deal of difficulty.

The electronics of the Critter are based around the Meped board. This custom PCB allows simple connection of bluetooth, sensors and even wifi. The board greatly reduces the complexity of the electronics. Instead of having to go through complicated circuit diagrams it is basically just plug and play. Using this board within a few minutes you have a robot that can see the world with its ultrasonic eyes and start moving.

Every single plastic part on the Critter is 3D printed. Since we designed it this way there are only 6 3D printed parts in the Kit and less than 2 dozen parts total (not counting the 12 screws). Making the Critter 3D printed ensured that anyone can build one anywhere in the world to take advantage of what it can offer.

The other advantage of 3D printing is that students can change and add to it. We will be releasing details of the Critter design so that kids can design new features like feet for his legs that provide different amounts of traction, or even extra sensors added to his shell.

### 4. Hopping bot

![](https://www.scientificamerican.com/sciam/cache/file/22695D32-212C-4BAB-AEAABB8CA8DB7AD9.jpg?w=590&h=393&4A7F31B9-6778-4B57-837B467E07F473BE)




Here is a simple running robot which you can easily make yourself. It has two C wheels driven by one plastic geared DC motor (100 RPM). The legs are made from PVC pipe.  Small humps were made on the outer side of each leg using hot glue. this kind of legs are known as wheg. Wheeled leg. It is actually hopping between the steps. Its motion is like Kangaroo.

The theories of aero- and hydrodynamics predict animal movement and device design in air and water through the computation of lift, drag and thrust forces. Although models of terrestrial legged locomotion have focused on interactions with solid ground, many animals move on substrates that flow in response to intrusion. However, locomotor-ground interaction models on such flowable ground are often unavailable. We developed a force model for arbitrarily-shaped legs and bodies moving freely in granular media, and used this &quot;tetra dynamics&quot; to predict a small legged robot&#39;s locomotion on granular media using various leg shapes and stride frequencies. Our study reveals a complex but generic dependence of stresses in granular media on intruder depth, orientation, and movement direction and gives insight into the effects of leg morphology and kinematics on movement.

### 5.Lizard Bot


![](https://tse4.mm.bing.net/th?id=OIP.o4KrJG-GTFJ8tBVU84rvHwHaHa&pid=Api&P=0&w=300&h=300)


This is bionic robot-lizard. It is control walking by three servos, the walking shape is imitate lizards and looks flexible and vivid. Infrared module is equipped, we can control the lizard walk by remote controller.

We can also add the sensors on the lizard, like obstacles avoiding, line following and so on. There are remaining pins on the sensor shield.

### References

#Books

 1.Biomimetic Robotics: Mechanisms and Control 1st Edition

by [Ranjan Vepa](https://www.amazon.com/Ranjan-Vepa/e/B001JSFCK0/ref=dp_byline_cont_book_1)  (Author)

 2.Biomimetic Robotics

by [Rowland Wilson](https://www.amazon.com/s/ref=dp_byline_sr_book_1?ie=UTF8&amp;field-author=Rowland+Wilson&amp;text=Rowland+Wilson&amp;sort=relevancerank&amp;search-alias=books) (Editor)

 3. Beastly Science: Reptile Robotics

  by John Townsend

### Some of the sites that helped us;

\*[https://www.youtube.com/watch?v=K926HAKRFvw](https://www.youtube.com/watch?v=K926HAKRFvw)

\*[https://www.youtube.com/watch?v=5Tq8dgVZLmI](https://www.youtube.com/watch?v=5Tq8dgVZLmI)

\*[https://www.youtube.com/watch?v=xHojMaarn2Q](https://www.youtube.com/watch?v=xHojMaarn2Q)

\*[http://biomimetics.mit.edu/videos](http://biomimetics.mit.edu/videos)

\*[https://makezine.com/2016/11/22/robot-quadruped-arduino-program/](https://makezine.com/2016/11/22/robot-quadruped-arduino-program/)

\*[https://create.arduino.cc/projecthub/mega-das/arduino-spider-robot-quadruped-57b832](https://create.arduino.cc/projecthub/mega-das/arduino-spider-robot-quadruped-57b832)

\*[https://www.youtube.com/watch?v=snRlid3Tcp0](https://www.youtube.com/watch?v=snRlid3Tcp0)

\*[https](https://www.youtube.com/watch?v=Vrpcf_1bQqo)[://www.youtube.com/watch?v=Vrpcf\_1bQqo](https://www.youtube.com/watch?v=Vrpcf_1bQqo)

\*[https://www.youtube.com/watch?v=6XYuVOC2kuA&amp;feature=emb\_logo](https://www.youtube.com/watch?v=6XYuVOC2kuA&amp;feature=emb_logo)

\*[https://www.youtube.com/watch?v=ZSc0fL-ZNBc](https://www.youtube.com/watch?v=ZSc0fL-ZNBc)

And many more