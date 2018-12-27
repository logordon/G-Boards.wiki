# Electronic Schematics
The hardest part about wiring is determining the wire length. Cutting down on excess wire is not only more efficient but saves you a lot of space for small form factor builds and enclosures. Below is the wiring schematic of the G-Boards V.1. Most notably the batteries are in a series configuration.

![Wiring Schematic](https://github.com/logordon/G-Boards/blob/master/Project%20Images/Schematic.JPG)

# Alternative Wiring
Loop-switch keys are an alternative to an anti-spark switch, however, they do not look professional and become a hassle to plug and unplug. Below is a image of the Vedder anti-spark switch that I used in this project. I realized that this anti-spark switch model has become outdated since I last revisited this project. Surface research on Ebay shows that electronic longboards have become so popular that you can purchase anti-spark switches with 12V and/or 5V rails for other periferals like LED strips.

![VESC](https://github.com/logordon/G-Boards/blob/master/Project%20Images/DSC06634.JPG)

During this project, I also experimented with a parallel connection. With this configuration I did not need to charge my board for 3 days, going from class to class on campus. In parallel configuration you get more range but you cannot enjoy the thrills of going fast. Since I changed the batteries into a series configuration, I am not able to put the board in full throttle. _My advice is that if you only have space for a 2 batteries, just go with the series configuration_.

![Parallel Harness](https://github.com/logordon/G-Boards/blob/master/Project%20Images/Parallel.JPG)

# VESC Programming
The best programming tool for the VESC is this [YouTube video](https://www.youtube.com/watch?v=v1glLDO-EjA&t=1059s). Just follow the tutorial and download the tool. I would not bother with the BLDC tool or other tools out there on the market because it is too complicated and difficult to connect the VESC to.
