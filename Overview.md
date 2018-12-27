# Overview
![GBoards](https://github.com/logordon/G-Boards/blob/master/Project%20Images/DSC06622.JPG)

This page will serve as a overview of all the key components that make up electric longboards, in general. I will explain my thought process and will briefly go over what these components do as well as go over what metrics you need to look at when picking parts to buy. Hopefully by the end of this page, you will have a greater understanding of how these parts go together and how to go about sourcing and purchasing or building more "_powerful or up-to-date_" components.

# In General
The G-Boards has 2 enclosures that house various major components. **The main design idea behind how I went about designing the enclosures was that I wanted it to be easy to choose between a parallel or series battery configuration. Batteries in parallel give you less speed but more range and batteries in series will give you more speed but less range.**

**Batteries**:
* 5000mAh 3S 40C Lipo Packs

**Electronics**:
* VESC
* Motor
* Anti-spark switch 

## Battery Packs
**Safety**:

The first thing you should concern yourself is being safe when dealing with batteries and taking care of the batteries in a safe manner. Li-Po batteries should be treated with care because not only do they take up the bulk of the project budget, damaging them in any way can shorten the life of the battery or even cause a fire. Now I am not going to teach you everything about batteries but here are some very well written guides on Li-Po batteries.
1. [Long but most detailed battery guide](https://rogershobbycenter.com/lipoguide/) 
2. [Quick and easy battery guide](http://thedronegirl.com/2016/07/26/care-lipo-batteries/)

_Other safety tips_:
* Do not cut both battery leads at the same time
* Store your batteries in a dry and air-tight container (_I used an air-tight, plastic ammo crate_)
* Tape off the leads when not in use

**Values and Calculations**:

The next thing you should look into when purchasing batteries is the values stated on the battery: cells, voltage, storage capacity and c-rating. To make this easier to understand, I have broken down the different values regarding Li-Po batteries below using the **5000mAh 3S 40C Li-Po Pack** from the project BOM.

* **Cells and Voltage**:

Li-Po batteries are comprised of individual cells. These individual cells have a nominal voltage about 3.7V and have a fully-charged voltage at 4.2V. The battery I selected for this project was a 3S battery, meaning it has 3 individual Li-Po cells wired in series. Calculation of the maximum pack voltage of the 5000mAh 3S 40C Li-Po pack is 4.2V x 3 cells, which will total to 12.6V. Furthermore, with 2 5000mAh 3S 40C Li-Po packs, we can wire them in series (25.2V total) or in parallel (12.6V total).

* **Storage Capacity**:

Range and speed can be calculated with the storage capacity value of the Li-Po battery. However, all things being said, calculations are calculations and real-world tests need to be made in order to determine the facts. These equations below will give you a very brief and general estimate to calculating the range and speed of the electric longboard.

**Range**: 3.7V (Li-Po nominal voltage) x cells (2 x 3 cells series = 6 cells) x Ah (5) = 111Wh / 10Wh (10Wh = 1km) = 11.1km

**Speed Calculator**: [ESK8 speed calculator](http://calc.esk8.it/#{%22batt-type-lipo%22:1,%22batt-cells%22:6,%22motor-kv%22:280,%22system-efficiency%22:60,%22motor-pulley-teeth%22:15,%22wheel-pulley-teeth%22:36,%22wheel-size%22:90}|)

## Electronics

* **VESC**: Vedder Electronic Speed Controller

_Benjamin Vedder_ is an awesome guy who created an open source electronic-speed-controller [Vedder-ESC = VESC](http://vedder.se/2015/01/vesc-open-source-esc/). The best thing about this VESC is that it can be used with sensor-less motors and still achieve a gradual ramp-up when you begin to accelerate the motor. This VESC can easily be programmed with a GUI tool to best optimize the performance of the motor.

* **Motor**:

Motors can be infuriating to pick and choose from because there are so many out there. Just pick a motor with the right dimensions, right specs and most importantly something you can afford. _There is no shame ordering parts from Aliexpress, the work just as good as branded motors_. _If they work, they work_. 

Generally all retailers will specify the size, KV and voltage of the motor. For example: "6368 BLDC outrunner brushless motor 190KV 280KV 620KV sensored sensorless 22-48V for electric balancing scooter e-skateboard" The **6368** is regards to the dimensions of the motor: 63mm wide by 68mm tall. The 22-48V is the acceptable range of voltage. The KV rating in very simple terms just means: _lower KV = higher torque and higher KV = lower torque_. Torque meaning the ability to climb hills, but in my experience  190KV to 280KV is an acceptable range for daily commutes.


* **Anti-Spark Switch**:

The _Vedder Anti-Spark Switch_ is a simple solution to a generic problem a lot of electric longboarder builders face. Without a battery management system (BMS) (_like this build_) you will need to unplug the batteries to charge them  and when you unplug a high voltage circuit there will be a spark. This can overtime damage the connectors. To remedy this issue, the anti-spark switch gradually ramps the voltage up and down so nothing sudden happens when you turn plug the battery into the system.



