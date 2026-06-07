This is my log of the work I put into this project, with an estimate of how much time I spent on each step!

### Making the schematic (2.5hr)
Okay, before anyone berates me for how long this basic schematic took me, I had to do a ton of research on the ICs I picked for this. I wanted a MCU that had a good wireless support, and bonus points if it had built in battery handling! All signs pointed at the Nice!Nano V2 (or more accurately, a cheap NRF52840 ProMicro).

I needed a motor driving IC that could handle two N20 DC motors at battery voltage, as well as be easy to solder by hand. I also needed to factor in availability, since most stores only really stocked stuff like L293x breakout boards and whatnot, and that wouldn't really work for my use case :(

I ended up picking up a DRV8833 because availabilty + i can hopefully learn to solder HTSSOP16 :/
![Schematic](assets/schem.png)

Later on, I added some sockets to break out unused pins for a future expansions but I am blank on ideas at the moment.

## Making the PCB (2hr)
So I started work on the PCB! most footprints are pretty standard, I got some MASSIVE 0805 handsolder stuff for all the caps, and then picked the default stuff for everything else. The motor drivers are supposed to be screw block terminals, but I might just solder a dupont wire because they can't be using THAT much current, right? 
I routed most of the stuff on standard 0.2mm traces, with the exception of some of the power related stuff (battery connector and the motor driver/motor).
![PCB F.Cu](assets/pcbf.png)
![PCB B.Cu](assets/pcbb.png)
Now I just need to get some art on this thing and make some wheels and whatnot :)