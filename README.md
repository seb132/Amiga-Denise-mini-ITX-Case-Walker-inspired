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

*	<b>Tuxbar81</b>, akka [nobodyisinocent](https://github.com/nobodyisinocent), for having built my Denise and, after that, for being an essential contributor to this project, with his ideas and his skills to design on KiCAD (and build!) every single PCB required on this project;  

* <b>Shoe</b>, from Enterlogics, for his constant enthusiasm since I shared the idea with him, for being there when I got bored at indecent hours of the day or of the night, waiting for trial prints from JLCPCB, and when I wanted to share more ideas for this project;  

*	<b>MrA.</b> for being the father of DENISE, taking the challenge of the mini-ITX form-factor to its utmost limits, and for accepting to provide me with some key design elements of his project that I needed to model the motherboard as precisely and realistically as possible;  

And the following people for their Open Source projects:  

* <b>SukkoPera</b> for the fantastic [OpenFlops](https://github.com/SukkoPera/OpenFlops);  

* <b>mrehkopf</b> for the unbelievable [Ginger](https://github.com/mrehkopf/Ginger);  

* <b>c0pperdragon</b>, <b>hogetlet67</b>, and <b>solarmon</b> for the [RGBtoHDMI](https://github.com/solarmon/RGBtoHDMI) revolution!  

## Specifications  

*	DENISE mini-ITX motherboard (170 mm x 170 mm) – Amiga 500+ replica;  
•	Power Supply: flex-ATX 1U;  
•	Internal floppy drive: yes, Gotek "OpenFlops" (specifically designed for the case  
•	External floppy drive: yes, DB23 port on separate breakout PCB at the back
•	Internal CD-ROM: yes, slim form factor (TEAC CD224E)
•	Stereo speakers: onboard 1.5” speakers, powered by an internal 2x 3W analogue Amplifier
•	Specific CPU relocator board, also relocating the Denise ECS video chip – the relocator allows for the installation of ‘030 accelerator cards such as the TF536 from TerribleFire or the 68030-TKv2 from Matze; the Relocator specific PCB also onboards all the electronic components to provide a separate ClockPort, and the components of a RGB2HDMI, ready to install a Pi0 for 31kHz compatible display (HDMI connection at the rear, on the same breakout PCB carrying the external floppy port)
•	2x Zorro expansion: RTG through GBAPII+ Mini and LAN board from Enterlogic (baseline)
•	Possibility to replace LAN card by USB card (Freeway, etc), with 2x USB ports accessible at the front of the case (through the Gotek PCB) 
•	 CF2IDE card reader, accessible from the front of the case, alternatively replaceable by SD card reader with extension (for SD2IDE adapter on accelerator board, of for direct connection to the Raspberry Pi of a PiStorm…
•	Illuminated ON/OF and Reset switches at the front of the case
•	Case cooling through large Noctua NF-A9x14HS thin fan (92 mm x 14 mm) mounted on the bottom of the case (can be replaced by cheap RGB Chinese fan from AliExpress)
•	Undermount and internal LED strips (optional – always ON when the machine is ON – I may change this in the future and include some switches…)
•	…
