![Ooooh! Denise!](Banner.jpg)  

# Amiga-Denise-mini-ITX-Case-Walker-inspired  
A 3D printed case inspired by and a tribute to the Commodore Walker last Amiga computer.  


## Context  
This case has been designed specifically for the “Denise”, the mini-ITx form-factor replica of the Commodore Amiga 500+, re-created by MrA. and distributed by Enterlogic.  

More information on the Denise project is available on the following link: [https://www.enterlogic.se/](https://www.enterlogic.se/?page_id=180).  

The Support for the Denise project (and for this Case) is through Discord. Please join the channel <b>#Retro Tinkering</b>, which you can connect to by clicking on the following link: https://discord.gg/T9sTn8fj.  

The design of this case is loosely inspired by the shapes of the Amiga Walker, the last (unborn) computer prototype released by AMIGA TECHNOLOGIES. It has been re-designed in 3D with Google SketchUp for the purpose of this project. However, all 3D models available and shared on this repository are under the neutral STereoLithography file format (STL).  

The dimensions of the original Walker prototype have been roughly reduced to 80% in all directions, allowing the case to sit nicely on an A4 size footprint.  


## Credits  

This project would have never been possible without the personal involvement of key people in the amazing Amiga community:  

*	<b>Tuxbar81</b>, akka [nobodyisinocent](https://github.com/nobodyisinocent), for having built my Denise and, after that, for being an essential contributor to this project, with his ideas and skills to design on KiCAD, and build every single PCB required on this project;  

* <b>Shoe</b>, from Enterlogics, for his constant enthusiasm since I shared the idea with him, for being there when I got bored at indecent hours of the day or of the night, waiting for trial prints from JLCPCB, and when I wanted to share more ideas for this project;  

*	<b>MrA.</b> for being the father of DENISE, taking the challenge of the mini-ITX form-factor to its utmost limits, and for accepting to provide me with some key design elements of his project that I needed to model the motherboard as precisely and realistically as possible;  

And the following people for their Open-Source Amiga projects:  

* <b>SukkoPera</b> for the fantastic [OpenFlops](https://github.com/SukkoPera/OpenFlops) Gotek drive;  

* <b>mrehkopf</b> for the unbelievable [Ginger](https://github.com/mrehkopf/Ginger) CPU relocating board;  

* <b>c0pperdragon</b>, <b>hogetlet67</b>, and <b>solarmon</b> for the [RGBtoHDMI](https://github.com/solarmon/RGBtoHDMI) revolution!  


## Specifications  

*	DENISE mini-ITX motherboard (170 mm x 170 mm) – the Amiga 500+ ECS replica;  

*	Power Supply: flex-ATX 1U;  

*	Internal floppy drive: yes, a revisit of the "OpenFlops" (specifically designed for the case);    

*	External floppy drive: yes, DB23 port on separate breakout PCB at the back;  

*	Internal CD-ROM: yes, Slim form-factor, Amiga compatible (TEAC CD224E);  

*	Stereo speakers: onboard 1.5” speakers, powered by an internal 2x 3W analogue Amplifier;  

*	Specific CPU relocator board, also relocating the Denise ECS video chip, inspired from "Ginger" – the relocator allows for the installation of ‘030 accelerator cards such as the TF536 from TerribleFire or the 68030-TKv2 from Matze; the Relocator specific PCB also onboards all the electronic components to provide a separate ClockPort, and the components of a RGB2HDMI, ready to install a Pi0 for 31kHz compatible display (HDMI connection at the rear, on the same breakout PCB carrying the external floppy port);  

*	2x ZorroII expansion cards, baseline of the project: RTG through a GBAPII+ Mini board re-designed by <b>Mr.A.</b>, and LAN/Ethernet through an Ariadne2 compatible board from Enterlogic;  

*	Possibility to replace the LAN/NIC card by a ZorroII USB card (Freeway, etc), with 2x USB ports accessible at the front of the case (through the Gotek PCB);  

*	 CF2IDE card reader, accessible from the front of the case, alternatively replaceable by SD card reader with extension cable (for SDtoIDE adapter on accelerator board, of for direct connection to the Raspberry Pi of a PiStorm…);  

•	Illuminated ON/OF and Reset switches at the front of the case;  

•	Case cooling through a large Noctua NF-A9x14HS thin fan (92 mm x 14 mm), mounted at the bottom of the case (can be replaced by cheap RGB Chinese fan from AliExpress);  

•	Undermount and internal LED strips (optional – LED strips are always ON when the machine is ON – I may change this in the future and include some switches…)  

•	…  


## CPU Relocator  

In the future (work in-progress), this main PCB of the project will have a separate version, designed for a PiStorm 500 to be installed together with a FrameThrower. It is currently under investigation to INCLUDE onto its PCB, all the components of the FrameThrower, similarly to its primary version,  onboarding a RGBtoHDMI… the design of this version is only at the early stages of the schematics, although it has been completed in the 3D modelling for space allocation.  


## FACIA DESIGNS  

The Official fascia design includes the openings for the speakers, and for the volume button of the analogue Amplifier.  

It also highlights the contents of the computer case, with a large cut-out of the Denise official Logo.  

A recessed rectangular area of 50 mm x 13 mm, on the bottom right corner of the facia, allows for a standard "Commodore Amiga" label to be custom-made by third-party talented artists (<b>Badgeman</b>, etc.).  

For those who do not want or do not need the speakers and the internal Amplifier, an alternative fascia design is proposed, with a faithful version of the Amiga Walker prototype design, including a 5.25” CD-Rom and a 3.5” floppy bezels.  

Of course, these fake devices’ bezels have also been put to scale (80% of their original sizes), and cannot be replaced to mount the real devices, which wouldn’t fit in the case anyway.  

I originally started to include the 5.25” CD-Rom and the 3.5” Amiga floppy drive in the design, but the case ended up being way too large for my taste, and too far from the mini-ITX spirit of the project...    

