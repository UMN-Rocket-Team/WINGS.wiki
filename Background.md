# Background

On most large rocket launches, multiple flight computers are flown to create redundancy in parachute deployment. Usually, these flight computers are developed separately by commercial, and sometimes in-house sources. Each of these flight computers will transmit with its own protocol and frequency. To collect all data coming from the rocket, the team needs to set up multiple embedded base/ground station radios, such as the teledongle or AIM base.

![Temp Wings Wiki 2025](https://github.com/user-attachments/assets/518a902d-d171-4af9-99ff-664db900c712)

It is worth noting that rocket payloads (such as the Leep, UFC, or some of the older IREC payloads) will often broadcast their telemetry and also require a ground station.

Ground station radios typically communicate to ground station desktop software through a virtual serial or USB port. The desktop software is then used to parse, display, and save this information.

With the current methodology, a flight with multiple redundant telemetry requires multiple laptops to be set up, each running its software to communicate with the embedded ground station.

Many of these ground stations can only be installed on certain operating systems, and lack features that would assist in recovering the rocket. For high-altitude flights, you often want to know how fast the rocket is descending, and whether or not parachutes have deployed. Some ground stations fail to deliver this information, opting to show a velocity graph that doesn't convey what the current decent velocity is.

Many ground stations will also simply statically display the last piece of data before they lose communication with the rocket. This can make it unclear exactly where the rocket landed if the ground station loses communication before touchdown, as there is no simple way of knowing which direction the wind was carrying the parachute when it lost contact.