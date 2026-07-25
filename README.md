![Ooooh! Denise!](Banner.jpg)  

# Amiga-Denise-Mini-ITX-Case-Walker-inspired  
A 3D printed case inspired by and a tribute to the Commodore Walker last Amiga computer.  


## 1. Context  
This case has been designed specifically for the “Denise”, the Mini-ITX form factor replica of the Commodore Amiga 500+, re-created by MrA. and distributed by Enterlogic.  

More information on the Denise project is available on the following link: [https://www.enterlogic.se/](https://www.enterlogic.se/?page_id=180).  

The Support for the Denise project (and for this Case) is through Discord. Please join the channel <b>#denise-smd</b> on the <b>Retro Tinkering</b> Discord server: https://discord.gg/T9sTn8fj.  

The design of this case is loosely inspired by the shapes of the Amiga Walker, the last (unborn) computer prototype released by AMIGA TECHNOLOGIES. It has been re-designed in 3D with Google SketchUp for the purpose of this project. However, all 3D models available and shared on this repository are under the neutral STereoLithography file format (STL).  

The dimensions of the original Walker prototype have been roughly reduced to 80% in all directions, allowing the case to sit nicely on an A4 size footprint.  


## 2. Credits  
This project would have never been possible without the personal involvement of key people in the amazing Amiga community:  

*	<b>Tuxbar81</b>, akka [nobodyisinocent](https://github.com/nobodyisinocent), for having built my Denise and, after that, for being an essential contributor to this project, with his ideas and skills to design on KiCAD, and build every single PCB required on this project;  

* <b>zxhoe</b>, from Enterlogic, for his constant enthusiasm since I shared the idea with him, for being there when I got bored at indecent hours of the day or of the night, waiting for trial prints from JLCPCB, and when I wanted to share more ideas for this project;  

*	<b>MrA.</b> for being the father of DENISE, taking the challenge of the mini-ITX form-factor to its utmost limits, and for accepting to provide me with some key design elements of his project that I needed to model the motherboard as precisely and realistically as possible;
 
![](./PICTURES/PICS-ILLUSTR/Denise_3D.jpg)  

And the following people for their Open-Source Amiga projects:  

* <b>SukkoPera</b> for the fantastic [OpenFlops](https://github.com/SukkoPera/OpenFlops) Gotek drive;  

* <b>mrehkopf</b> for the unbelievable [Ginger](https://github.com/mrehkopf/Ginger) CPU relocating board;  

* <b>c0pperdragon</b>, <b>hogetlet67</b>, and <b>solarmon</b> for the [RGB-to-HDMI](https://github.com/solarmon/RGBtoHDMI) revolution!  


## 3.Specifications  
![](./PICTURES/PICS-ILLUSTR/Specifications.jpg)  

*	The case (almost) fits on a A4 page. Dimensions are L 30.80 cm x W 22.20 cm x H 21.30 cm;

*	DENISE mini-ITX motherboard (170 mm x 170 mm) – the Amiga 500+ ECS replica;  

*	Power Supply: flex-ATX 1U;  

*	Internal floppy drive: yes, a revisit of the "OpenFlops" (specifically designed for the case);    

*	External floppy drive: yes, DB23 port on separate breakout PCB at the back;  

*	Internal CD-ROM: yes, Slim form-factor, Amiga compatible (TEAC CD224E);  

*	Stereo speakers: onboard 1.5” speakers, powered by an internal 2x 3W analogue Amplifier;  

*	Specific CPU relocator board, also relocating the Denise ECS video chip, inspired from "Ginger" – the relocator allows for the installation of ‘030 accelerator cards such as the TF536 from <b>TerribleFire</b> or the 68030-TKv2 from <b>Matze</b>; the Relocator specific PCB also onboards all the electronic components to provide a separate ClockPort, and the components of a RGB2HDMI, ready to install a Pi0 for 31kHz compatible display (HDMI connection at the rear, on the same breakout PCB carrying the external floppy port);  

*	2x ZorroII expansion cards, baseline of the project: RTG through a GBAPII+ Mini board re-designed by <b>Mr.A.</b>, and LAN/Ethernet through an Ariadne2 compatible board from Enterlogic;  

*	Possibility to replace the LAN/NIC card by a ZorroII USB card (Freeway, etc), with 2x USB ports accessible at the front of the case (through the Gotek PCB);  

*	 CF2IDE card reader, accessible from the front of the case, alternatively replaceable by SD card reader with extension cable (for SDtoIDE adapter on accelerator board, of for direct connection to the Raspberry Pi of a PiStorm…);  

*	Illuminated ON/OF and Reset switches at the front of the case;  

*	Case cooling through a large Noctua NF-A9x14HS thin fan (92 mm x 14 mm), mounted at the bottom of the case (can be replaced by cheap RGB Chinese fan from AliExpress);  

*	Undermount and internal LED strips (optional – LED strips are always ON when the machine is ON – I may change this in the future and include some switches…)  

*	…  


## 4. Project Status :+1:  
<b>DISCLAIMER #1: this project is still few months away from being completed!  
Building this case <ins>today</ins> is at your own risks and costs!  

DISCLAIMER #2: building the Walker Case for Denise is <ins>expensive</ins>!  
To date, almost $1,000 AU has been spent in printing trials and design validations, and more than that to choose the AliExpress parts for it!  
... And we almost haven't produced any of the small PCBs needed for the Case, or even completed their designs and tests!  
Again, feel free to follow-up on Discord and here to see how we are progressing and how comfortable you are to spend some $$ into it!  

To date:</b>

```diff
++ The DENISE board is assembled and working;
++ The PSU is sourced (2 models);
++ The TF536, the 68030-TKv2 and the LAN cards are sourced and working;
+ The Case's 3D parts are designed, validated, and printed, but not FULLY ASSEMBLED; 
+ The Amplifier and the Speakers are sourced but NOT TESTED;
++ All small hardware is identified and sourced (CFtoIDE adapter, SD extension, ON/OFF & Reset switches, LED strips, fasteners...); 
- The PCB "OpenFlops Walker Edition" is completely designed, but NOT PRODUCED or TESTED;
- The PCB "Rear VGA/Floppy/HDMI Breakout" is completely designed, but NOT PRODUCED or TESTED;
- The PCB "Floppy Ribbon" is completely designed, but NOT PRODUCED;
- The PCB "Clockport & Amplifier Breakout" is completely designed, but NOT PRODUCED;
- The 2x IDE relocator PCBs are completely designed, but NOT PRODUCED (for TF or TK board);
-- The PCB "Mega CPU Relocator" design is still IN PROGRESS;
```

## 5. Boards Configurations & Modifications  
For the best experience with the Denise Walker Case, please follow the recommendations below:  

*	<b>DENISE motherboard</b>: the front connectors PWR, RST, LED, as well as the jumpers JP2 and JP3 can be advantageously replaced by 90 degrees angled versions, for easier access with the jumpers or with the DuPont cables connected to the front switches, once the case is fully assembled:

    *	PWR/RST/LED connector: Adam Tech ref. <b>PH1RB-06-UA</b>  

        *	Digikey: [2057-PH1RB-06-UA-ND](https://www.digikey.com.au/en/products/detail/adam-tech/ph1rb-06-ua/9830592)  
        *	Mouser: [737-PH1RB-06-UA](https://au.mouser.com/ProductDetail/Adam-Tech/PH1RB-06-UA?qs=HoCaDK9Nz5ena%252ButqymsXQ%3D%3D)  

    *	JP2/JP3 connector: Adam Tech ref. <b>PH2RA-04-UA</b>  

        *	Digikey: [2057-PH2RA-04-UA-ND](https://www.digikey.com.au/en/products/detail/adam-tech/PH2RA-04-UA/9830448)  
        *	Mouser: [737-PH2RA-04-UA](https://au.mouser.com/ProductDetail/Adam-Tech/PH2RA-04-UA?qs=HoCaDK9Nz5cRl%2FbR7CiGNQ%3D%3D)

![](./PICTURES/PICS-ILLUSTR/Replacement_Connectors.jpg)  

*	<b>Accelerator Boards</b>: the IDE port of the TF536 or the 68030-TKv2 must be buffered for the long ribbon IDE cable to function properly with 2x devices (CF-to-IDE and CD-ROM).  


## 6. Facia Designs  
The Official facia design includes the openings for the speakers, and for the volume button of the analogue Amplifier.  

It also highlights the contents of the computer case, with a large cut-out of the Denise official Logo<b><sup>1</sup></b>.  

A recessed rectangular area of 50 mm x 13 mm, on the bottom right corner of the facia, allows for a standard "Commodore Amiga" label to be custom-made by third-party talented artists (<b>Badgeman</b>, etc.).  

For those who do not want or do not need the speakers and the internal Amplifier, an alternative facia design is proposed, with a faithful version of the Amiga Walker prototype design, including a 5.25” CD-Rom and a 3.5” floppy bezels.  

Of course, these fake devices’ bezels have also been put to scale (80% of their original sizes), and cannot be replaced to mount the real devices, which wouldn’t fit in the case anyway.  

I originally started to include the 5.25” CD-Rom and the 3.5” Amiga floppy drive in the design, but the case ended up being way too large for my taste, and too far from the mini-ITX spirit of the project...  

![](./PICTURES/PICS-ILLUSTR/Case_Facias.jpg)  

<b><sup>1</sup></b> <sub><i>All credits to the beautiful DENISE logo must go to its creator: [Andréas Söderberg](https://andreas-soderberg.se/).</i></sub>  


## 7. Case Manufacturing - 3D Printing the Parts  
All the STL files you need are in the [STL](./STL/) folder and sub-folders of this repository.  

The sub-folders contain principally the 2 versions of the available facias, and a TOOLS folder which we will explain further.  

For the LAN flange cover, you will have to choose the version “L” if you want to install the LAN card in the furthest Zorro Port or the version “R” if your LAN card will be in the closest Zorro Port.  

Once you have chosen the front facia you want for your own case, you will need to 3D print the following parts, in the following quantities:  

### <ins>MAIN PARTS</ins>  

| FILE NAME | REV. | DESIGNATION | QTY |
| :--- | :--- | :---: | :---: |
|[MAIN_LOWER_PART](./STL/MAIN_LOWER_PART_v1.0.stl) |v1.0|Bottom part of the Walker case |1|  
|[MAIN_UPPER_PART](./STL/MAIN_UPPER_PART_v1.0.stl) |v1.0|Top part of the Walker case |1|
|[LAN_FLANGE_L (or _R)](./STL/LAN_FLANGE_R_v1.0.stl) |v1.0|RJ45 LAN flange cover |1|
|[PSU_VERTICAL_BRACKETS](./STL/PSU_VERTICAL_BRACKETS_v1.0.stl) |v1.0|2 vertical brackets holding the PSU bracket |2|
|[PSU_TRANSVERSAL_BRACKET](.STL/PSU_TRANSVERSAL_BRACKET_v1.0.stl) |v1.0|Main PSU bracket |1|
|[SPEAKERS_BACK_PLATES](./STL/SPEAKERS_BACK_PLATES_v1.0.stl) |v1.0|The parts which allow to mount the speakers |2|
|[SPEAKERS_FRONT_FRAMES](./STL/SPEAKERS_FRONT_FRAMES_v1.0.stl) |v1.0|(optional) Fabrics frame to hide the speakers |2|
|[CD_BRACKET](./STL/CD_BRACKET_v1.0.stl) |v1.0|To hold the Slim CD in place |1|
|[CARD_BRACKET_CF](./STL/CARD_BRACKET_CF_v1.0.stl) |v1.0|To hold the CF2IDE adapter |1|
|[CARD_BRACKET_SD](./STL/CARD_BRACKET_SD_v1.0.stl) |v1.0|(optional) If you prefer SD cards rather than CF |-|

### <ins>FACIA_OFFICIAL (Option 1)</ins>  

| FILE NAME | REV. | DESIGNATION | QTY |
| :--- | :--- | :---: | :---: |
|[FACIA_DENISE](./STL/FACIA_OFFICIAL/FACIA_DENISE_v1.0.stl)	|v1.0|Main part of the Facia	|1|
|[FACIA_LOGO_DENISE_D](./STL/FACIA_OFFICIAL/FACIA_LOGO_DENISE_D_v1.0.stl)	|v1.0|The inner part of the “Denise” logo (D letter)	|1|
|[FACIA_LOGO_DENISE_E](./STL/FACIA_OFFICIAL/FACIA_LOGO_DENISE_E_v1.0.stl)	|v1.0|The inner part of the “Denise” logo (E letter)	|2|
|[FACIA_LOCK_PINS](./STL/FACIA_OFFICIAL/FACIA_LOCK_PINS_v1.0.stl)	|v1.0|Parts which hold the facia in place	|3|

### <ins>FACIA_WALKER_REPLICA (Option 2)</ins>  

| FILE NAME | REV. | DESIGNATION | QTY |
| :--- | :--- | :---: | :---: |
|[FACIA_WALKER_REPLICA](./STL/FACIA_WALKER_REPLICA/FACIA_WALKER_REPLICA_v1.0.stl)	|v1.0|Main part of the Facia	|1|
|[FACIA_WALKER_CD](./STL/FACIA_WALKER_REPLICA/FACIA_WALKER_CD_v1.0.stl)	|v1.0|The 4/5th scaled CD-Rom 5.25” front bezel	|1|
|[FACIA_WALKER_FLOPPY](./STL/FACIA_WALKER_REPLICA/FACIA_WALKER_FLOPPY_v1.0.stl)	|v1.0|The 4/5th scaled Floppy drive 3.5” front bezel	|1|
|[FACIA_LOCK_PINS](./STL/FACIA_WALKER_REPLICA/FACIA_LOCK_PINS_v1.0.stl)	|v1.0|Parts which hold the facia in place	|3|

The design has been validated using JLCPCB, SLA 3D printing services. Multiple trials have been made, and design changes during the development. The parts have been printed specifically with <b>JLC Black Resin</b>, which provides a great surface finish, precise tolerances, and excellent mechanical properties.  

The JLC Black Resin has a nice colour finish, pretty faithful to the colour and satin aspect of the Amiga Walker, and can be left unpainted. However, due to the limitations of the 3D software used to design those parts (or of the skills of the designer itself!), the upper part of the case is presenting some angles, which should have been nicer if radiuses could have been modelled on those edges, which wasn’t the case.  

If you would like to improve the finish, the upper case can absolutely be sanded and reworked, but then it will probably need to be professionally painted for the best finish aspect…  

If you are printing the Walker Replica facia, we recommend to print the CD-Rom and the Floppy bezels with the <b>9600 Resin</b> from JLCPCB (white), which we also recommend to be painted with the appropriate spray can paint, in the whitish Amiga 1200 tone (this resin indeed tends to turn yellow pretty quickly, if left raw from 3D printing).  

If you intend to use other manufacturers, or materials, you will be on your own as to the quality outcome, and to the eventual needs to modify the design, for example to increase the mechanical stiffnesses, or to adjust the holes receiving the brass inserts. Unfortunately, we will not support any process we haven’t validated ourselves.  

<i><ins>Note:</ins> as the return of experience from the Amiga Community will grow, I may include some approved manufacturers or alternative materials or processes (for example for cost reductions), or even add to this repository some modified 3D designs or variants to accommodate the specificities of such alternatives.</i>  


## 8. Parts Preparation  
If you’ve been printing the parts with JLCPCB in their JLC Black Resin, the exposed surfaces should be cosmetically excellent, with no need for further action.  

However, their surface preparation process is slightly “oily”, so the holes for installation of brass inserts (see next section) will require a proper cleaning – I recommend alcohol (IPA), applied with a cotton swab and dried with the other side, to make sure the bonding process will be as good a s possible.  

The MAIN_LOWER_PART though, has been designed with an added stiffening grid, to limit the warping of the part during 3D printing (the first attempts to print this shoe box – no pun intended – were indeed quite spectacularly warped along the longitudinal axis…).  

This stiffening grid (in red below) can be snapped-off with a pair of cutting pliers. Do not cut too close to the part you want to keep, or the brittleness of the resin may take a chip off the part you want to keep (it is not a drama as it is a hidden area when assembled, but still…).  

![](./PICTURES/PICS-ILLUSTR/MAIN_LOWER_PART_Snap-off.jpg)  

If a piece of the stiffening structure is still attached to the MAIN_LOWER_PART, its design includes a weak point on the area where it connects to the part, so just bend it vertically and it will snap-off neatly… or use a small saw or a DREMEL, if you want to be more careful.  


## 9. Brass Inserts Installation  
Once 3D printed, some of the resin parts will require M3 or M4 brass inserts to be glued to them, in order to assemble the case, or to attach the PCBs to the case.  

The dimensions of the holes have been optimized for the installation of the following inserts:  

*	AliExpress Link: https://www.aliexpress.com/item/1005009609935500.html  
    * M3: ref. A09-40-03 (M3x OD5mm, length 6 mm);  
    *	M4: ref. A09-40-02 (M4x OD6mm, length 6 mm);
    *	M4: ref. A09-40-02 (M4x OD6mm, length 8 mm).  

![](./PICTURES/PICS-ILLUSTR/Inserts.jpg)  

In total, <b>27 x M3</b> inserts (L= 6 mm), and <b>6 x M4</b> inserts (4x L= 8 mm and 2x L= 6 mm) are required to complete the preparation before assembling the case. Some of them are unfortunately not easy to install, and I may revisit the design, in particular of the MAIN_UPPER_PART to reverse the access to the screw holding the Amplifier in place.  

The chosen inserts are blind, to prevent the risk of polluting the threads with glue during the bonding process.  

To glue the inserts in place, you can either use Cyanoacrylates (instant super-glue) or some bi-components Epoxy glue, whatever you are comfortable with. There are tutorials available on the Internet to decide what suits you better.  

My only recommendations: make sure the surfaces are clean and dry before to proceed, always use the minimum glue possible, push the inserts right to the bottom of their holes (the insert should not protrude from its hole<b><sup>2</sup></b>), and wipe and clean any excess of glue before it dries.  

<b><sup>2</sup></b> <sub><i>if the insert is protruding from its hole, it is probably because the Epoxy glue you are using is too thick and cannot flow out of the hole when pushing the insert in.</i></sub>

You will need:  

*	<b>11 x M3</b> inserts and <b>6 x M4</b> inserts on the MAIN_LOWER_PART (the 4x 8 mm long are for the motherboard);

![](./PICTURES/PICS-ILLUSTR/MAIN_LOWER_PART_Inserts.jpg)  

*	 <b>1 x M3</b> insert on the MAIN_UPPER_PART;

![](./PICTURES/PICS-ILLUSTR/MAIN_UPPER_PART_Inserts.jpg)  

*	 <b>1 x M3</b> insert on each PSU_VERTICAL_BRACKETS (so 2 in total);  
*	 <b>2 x M3</b> inserts on the PSU_TRANSVERSAL_BRACKET;

![](./PICTURES/PICS-ILLUSTR/PSU_BRACKETS_Inserts.jpg)  

*	 <b>4 x M3</b> inserts on each SPEAKERS_BACK_PLATES (so 8 in total);

![](./PICTURES/PICS-ILLUSTR/SPEAKERS_Inserts.jpg)  

*	 <b>3 x M3</b> inserts on the main part of any FACIA you are printing.

![](./PICTURES/PICS-ILLUSTR/FACIA_Inserts.jpg)  


## 10. Power Supply  
The Walker Case has been designed to be powered by a Flex-ATX 1U mini-PSU.  

More specifically, the 2 following PSUs have been modelled for the 3D design of the Case:  

* <b>Standard PSU</b> (FSP270-60LE): https://www.aliexpress.com/item/1005008487967660.html  
* <b>Modular PSU</b> (Metalfish Flex 300W):  https://www.aliexpress.com/item/1005010151665903.html

![](./PICTURES/PICS-ILLUSTR/Standard_and_Modular_PSUs.jpg)  

Although the Case is able to accommodate both models, my preference goes to the modular one due to cable management considerations. On that purpose, I am recommending the use of a short ATX Power Cable (14-Pin to 24-Pin) to connect to the DENISE motherboard, such as: https://www.aliexpress.com/item/1005009667976772.html  


## 11. Ventilation of the Case  
A large and thin NOCTUA fan (model <b>NF-A9x14-PWM</b>), is installed at the bottom of the case.  

With its 92 mm diameter but only 15 mm thick, this fan is not blowing air under DENISE (she is not Marylin Monroe!) but is extracting air out of the Walker Case.  

The natural circulation of air and the airflow is coming from the front of the case, allowed through the gills above the OpenFlops / Gotek PCB.  

![](./PICTURES/PICS-ILLUSTR/Noctua_Fan_under_the_Case_Arrows_Blue.jpg)  


## 12. CD-Rom TEAC CD-224E-R  
After several attempts to install a 5.25” CD-Rom in the case, I finally dropped the idea, as I couldn’t find a nice solution for its integration, and it was making the case too big for my idea of a mini-ITX Amiga…  

Then I thought: “What about a Slim-CD-Rom?”  

I knew the TEAC CD-224E is compatible with the Amiga (it is a 24X IDE CD-Rom, and not a CD-Burner though, but I can live with that), and I had one in hand that I could model rapidly, so I started to tinkle with its location, until I decided to install it at the bottom of the case, on the MAIN_LOWER_PART.  

![](./PICTURES/PICS-ILLUSTR/TEAC_CD-224E-R_with_Logo.jpg)  

Because I thought it was a great idea (lol), I used the 44-Pin IDE connector position, at the back of the CD, as a transversal distance reference for the IDE ribbon cable, and I aligned all the connectors to that reference, for cable management purpose (again!): the CD-Rom’s IDE connector, the CF-to-IDE adapter’s connector, and the 68030-accelerator board’s IDE connector.  

Since the TF536 also has a 44-Pin IDE connector, the location of the CD-Rom and the design of the CPU Relocator have been adjusted to match and directly align all the connectors.
For the 68030-TKv2, which has a 40-Pin IDE connector onboard, I decided to design a small IDE-type connector changer PCB, so I could align a 44-Pin IDE connector, with all the other devices and with the IDE ribbon cable, even for this board.  

What I didn’t know at that time, while freezing the location of all components in the case, is that the “Desktop Adapter” (the name for the small PCB at the back of the Slim CD-Rom which has the IDE connector attached to it), was a generic model with no specific reference that I can easily share so people can be sure it will fit the same way in their own cases.  

Even worst: I discovered that many other adapters for Slim CD-Roms are also “generic” and have their IDE connectors at various other locations on the Desktop Adapter, even for the same model of CD-Rom!  

Not good news for my “OCD” and obsession for tidy cable management… :persevere:


## 13. Screws, Nuts, and other Fasteners  
In this section, we will try to provide the list and links to the required standard fasteners.  

In particular because the brass inserts used are blind, it is important to use screws of the appropriate length for the various assemblies. If too long, the screw will hit the bottom of the insert, and chances are that you are going to damage the bonded assembly.  

### Hexagonal Standoffs  
* For DENISE motherboard (qty 4 required): https://www.aliexpress.com/item/1005002952338852.html  
  <sup>M4 Thread / Length 6 mm
  </sup>
* For the Amp & ClockPort Breakout PCB (qty 3 required): same link  
  <sup>M3 Thread / Length 6 mm
  </sup>
  
### M4 Thumb Screws  
* To lock the case (qty 2 required): https://www.aliexpress.com/item/1005008677373301.html  
  <sup>Anodized Black / M4 Thread / Length 8 mm
  </sup>  

### M4 Screws  
* For DENISE motherboard (qty 4 required): https://www.aliexpress.com/item/1005004389231856.html  
  <sup>Anodized Purple / M4 Thread / Length 6 mm
  </sup>  

### M3 Screws  
* For all assemblies of 3D print parts: https://www.aliexpress.com/item/1005009291623750.html  
  <sup>M4 Thread / Various Lengths: 6 mm,  8 mm and 10 mm
  </sup>  
*  For all PCB mounting in the Case: https://www.aliexpress.com/item/1005004389231856.html  
  <sup>Anodized "PCB Colour" / M3 Thread / Length 6 mm
  </sup>  

### M2 Bolts  

For the CF Card Bracket assembly, a total of 4 bolts is required (Screw + Nut):  

* Screws: https://www.aliexpress.com/item/1005009237990148.html  
  <sup>M2 Thread / Length 10 mm / Qty 4 required
  </sup>  
* Lock Nuts: https://www.aliexpress.com/item/1005008314277777.html  
  <sup>M2 Thread / Qty 4 required
  </sup>  

### Washers  
* For PCB protection: https://www.aliexpress.com/item/1005004627931370.html  
  <sup>M3 x 6 mm / M4 x 8 mm
  </sup>

### Lock Nuts  
You will need 1x M3 Lock Nut to attach ONE of the 3x M3 stand-offs required to mount the Amp & ClockPort Breakout PCB on the PSU_TRANSVERSAL_BRACKET.  

You can source it on the same link than the M2 Bolts (and you'll have plenty of spares for future projects! :laughing: ).  


## 14. Other Parts Required Before Final Assembly
In this section, we will provide the list and links to the other items, hardware and equipment required in the DENISE Walker Case.  

### Switches  
* ON/OF Switch: https://www.aliexpress.com/item/1005009242656603.html  
  <sup>Diam.12 mm / Blue LED / ON/OFF logo / 12-24V / Momentary or Locking (to be confirmed)  
  </sup>
* Reset Switch: https://www.aliexpress.com/item/4000478401118.html  
  <sup>Diam.8 mm / Red LED / 12-24V / Momentary  
  </sup>
* Wires (for the Reset Switch): https://www.aliexpress.com/item/1005007202779956.html  

### Speakers  
* 40 mm / 1.5" Speakers: https://www.aliexpress.com/item/1005007333711504.html

### Amplifier  
* TEA2025B Amplifier: https://www.aliexpress.com/item/1005009268828228.html

### CF-to-IDE Adapter  
* Must be a V.H2 adapter to work on Amiga: https://www.aliexpress.com/item/33003270607.html  
 
### SD Card Extension Cable  
I chose 25 cm of cable, but shorter probably could work too (I did not test the PiStorm 500 yet).  
* SD Card Reader: https://www.aliexpress.com/item/1005003299104936.html  
 <sup>TF-TF (if you use micro-SD) or TF-SD (if you prefer full size SD0 / Cable Length 25 cm
 </sup>
 
### Cables  
* 4-Pin Fan to PSU Cable (if Molex): https://www.aliexpress.com/item/32858198601.html  
  <sup>1-Port / Length 0.25 m  
  </sup>
* 4-Pin Fan to PSU Cable (if SATA): https://www.aliexpress.com/item/1005004456086323.html  
  <sup>Qty 1 / Length 0.27 m  
  </sup>
* Motherboard Internal Audio Cable: https://www.aliexpress.com/item/1005006389290211.html  
  <sup>Female to Female / Length 50 cm (30 cm could work too...) / 3 Pin 10 Pces  
  </sup>
* Motherboard LED+/- Splitter Cable: https://www.aliexpress.com/item/1005008733424881.html  
  <sup>To split the LED+/- lighting signal to the 2x illuminated switches on the case (ON/OFF and Reset)  
  </sup>   
*	HDMI Cable for RGB-to-HDMI: https://www.aliexpress.com/item/1005007287739531.html  
  <sup>Color C (Mini-HDMI to HDMI) / Length 30 cm  
 	</sup>  
*	HDMI Cable (PiStorm 500): TBC after development.  

### LED Strips  
I will add some link here when I'll confirm that the ones I bought for this project are OK... :sweat_smile:  


## 15. Other PCBs required  
To take full advantage of the Denise Walker Case, you will need to add few PCBs which have been designed and are available on the GitHub repositories of <b>nobodyisinocent</b>.
Those PBCs are:  

### The Mega CPU Relocator  
This PCB is connected to the Denise Motherboard, clipped on the socket of the Motorola 68000 and on the socket of the Denise IC.  
In its current version, this PCB contains 3 different circuits:  

* A main CPU socket relocation, to change the position of the accelerator board on the motherboard (TF536 or 68030-TKv2) and inside the case, away from the ZORRO II connectors and from the memory board;  
* A single ClockPort circuit connected to the 68000 socket pins, inspired from the GINGER project;  
* A RGB-to-HDMI "CPLD version", picking the Denise signals, and onboarding all components and a connector for the Pi-Zero board, processing the video signals.  

![](./PICTURES/PICS-ILLUSTR/WIP_PCB_Mega_CPU_Relocator.jpg)  

### The OpenFlops “Walker Edition”  
This is "only" the OpenFlops project, re-arranged to fit on a PCB suitable for the Dehttps://github.com/seb132/Amiga-Denise-mini-ITX-Case-Walker-inspired/blob/main/README.mdnise Walker case:  

![](./PICTURES/PICS-ILLUSTR/PCB_OpenFlops_Walker_Edition.jpg)  

<a id="rear-breakout"></a>
### The Rear VGA/Floppy/HDMI Breakout  
This PCB is mounted on the MAIN_LOWER_PART, and adds a second line of connectors at the back of the Denise computer.  
It also contains 3 different circuits:  

* A DB15 VGA Port and a hardware switch, to send to a single capable monitor the video signal from the Denise Motherboard (native Amiga signal), and the RTG signal from the GBAPII+ Mini;  
* A DB23 Floppy Port, to connect to external floppy drives;  
* A HDMI Port, to connect the RGB-to-HDMI output, or the PiStorm / FrameThrower output, to a second monitor or to another input of the main monitor.  

![](./PICTURES/PICS-ILLUSTR/PCB_Rear_Breakout.jpg)  

### The Floppy Ribbon PCB  
Due to the compacity of the Denise motherboard, we realized that connecting the <b>Rear VGA/Floppy/HDMI Breakout</b> PCB to the motherboard with ribbon cables would not be very easy.  

Therefore, we decided to create a small vertical PCB, to replace the ribbon cables, and we redesigned the <b>Rear VGA/Floppy/HDMI Breakout</b> PCB to receive its connections to the motherboard from the bottom.  

![](./PICTURES/PICS-ILLUSTR/PCB_Floppy_Ribbon.jpg)  

<a id="amp-breakout"></a>
### The ClockPort & Amplifier Breakout  
This PCB is attached to the Bottom Part of the case, on the PSU_TRANSVERSAL_BRACKET.  
It contains 2 different circuits:  

* A ClockPort relocator, picking the signals of the clockport on the Mega CPU Relocator, to attach various Amiga cards (this PCB has been designed with the <b>A314CP</b> and the <b>Picowifi</b> in mind - other ClockPort cards to be confirmed).  
* a Breakout Board to the Analogue Amplifier. The PCB collects all the audio signals and power supply required to feed the amplifier, connected to it through a custom-made cable, via a 5-Pin Molex quick-connector (the amplifier being attached to the Top Part of the case, directly on the MAIN_UPPER_PART).   

![](./PICTURES/PICS-ILLUSTR/PCB_Clockport_&_Amp.Breakout.jpg)  

### The IDE Relocators  
These PCBs are to be used in accordance with your Accelerator Board.  

These adapter boards both ensure that the same IDE cable can be used, independently of the Accelerator Board installed and, for the personal satisfaction of my "OCD", they exactly align the 44-Pin connectors of the Boards with the CF-to-IDE and with the CD-ROM IDE connectors.  

There is a version for the TF536, which is only changing the orientation of the 44-Pin connector, to avoid twisting the ribbon IDE cable inside the case.  

![](./PICTURES/PICS-ILLUSTR/PCB_IDE_Relocator_44to44.jpg)  

The other version is for the 68030-TKv2, from Matze. This second one also changes the IDE connector's type from the 40-Pin type on the 68030-TKv2 card, to the 44-Pins type used on rest of the IDE chain, to avoid a complex custom-made cable to be used.  

![](./PICTURES/PICS-ILLUSTR/PCB_IDE_Relocator_40to44.jpg)  

For all these PCBs, the required production information (Gerbers, Locators, BOMs...) are freely available on the respective repositories of their creator.  

Thanks [nobodyisinocent](https://github.com/nobodyisinocent)! :blush:  

<p align="center">
  <img src="./PICTURES/PICS-ILLUSTR/Tuxbar81.jpg" width="640" alt="nobodyisinocent" />
</p>


## 16. Mega CPU Relocator Future Development  
In the future (work in-progress), this main PCB of the project will have a separate version, designed for a PiStorm 500 to be installed together with a FrameThrower.  

It is currently under investigation to even INCLUDE onto its PCB all the components of the FrameThrower, similarly to the first version of the Mega CPU Relocator, which already onboards the components of a RGB-to-HDMI…  

The design of the PiStorm version of the Mega CPU Relocator is only at the early stages of the schematics, although it has been completed in the 3D modelling for space allocation.  

![](./PICTURES/PICS-ILLUSTR/CPU_Relocator_PiStorm.jpg)  


## 17. Custom Cables Required  
Besides the cables you can directly source from AliExpress, that have been linked in the previous sections, you will have to build various cables yourself. These cables are:  

### Motherboard Video Cable  
This cable also connects the Denise Motherboard to the Rear VGA/Floppy/HDMI Breakout PCB. It is a 10 wires flat ribbon cable, with 1.0 mm pitch, and 2.0 mm pitch IDC 10-Pin floppy connectors, crimped at each end.  

* Flat Cable: https://www.aliexpress.com/item/1005006263028665.html  
  <sup>10P / 1 Meter  
  </sup>  
* IDC connector (Qty 2): Molex ref. <b>087568-1073</b>
    * Digikey: [WM14310-ND](https://www.digikey.com.au/en/products/detail/molex/0875681073/699259)  
    * Mouser: [538-87568-1073](https://au.mouser.com/ProductDetail/Molex/87568-1073?qs=8PELaTI4Pt8t%2FPfbUnDDZA%3D%3D)  
*	Length & Design: Connector #1 UP <--- 50 mm ---> Connector #2 DOWN
![](./PICTURES/PICS-ILLUSTR/Cable-Video.jpg)  

### ClockPort Cable  
This cable connects the Mega CPU Relocator PCB to the ClockPort & Amp Breakout PCB. It is a 22 wires flat ribbon cable, with 1.0 mm pitch, and 2.0 mm pitch IDC 22-Pin floppy connectors, crimped at each end.  

* Flat Cable: https://www.aliexpress.com/item/1005006263028665.html  
  <sup>24P (remove 2!) / 1 Meter  
  </sup>  
* IDC connector (Qty 2): Molex ref. <b>087568-2293</b>
    * Digikey: [WM14322-ND](https://www.digikey.com.au/en/products/detail/molex/0875682293/699264)  
    * Mouser: [538-87568-2293](https://au.mouser.com/ProductDetail/Molex/87568-2293?qs=%2FB1RQGSXGA%252BTRdC1SOOQZQ%3D%3D)  
*	Length & Design: Connector #1 UP <--- 60 mm ---> Connector #2 UP  
![](./PICTURES/PICS-ILLUSTR/Cable-Clockport.jpg)  

### RTG Video Cable  
This cable connects the GBAPII+ Mini board to Rear the VGA/Floppy/HDMI Breakout PCB. It is a 20 wires flat ribbon cable, with 1.0 mm pitch, and 2.0 mm pitch IDC 20-Pin floppy connectors, crimped at each end.  

* Flat Cable: https://www.aliexpress.com/item/1005006263028665.html  
  <sup>20P / 1 Meter  
  </sup>  
* IDC connector (Qty 2): Molex ref. <b>087568-2093</b>
    * Digikey: [WM14320-ND](https://www.digikey.com.au/en/products/detail/molex/0875682093/699263)  
    * Mouser: [538-87568-2093](https://au.mouser.com/ProductDetail/Molex/87568-2093?qs=FvmhYe8IiUlhaed8ZyQrCA%3D%3D)  
*	Length & Design: Connector #1 UP <--- 150 mm ---> Connector #2 DOWN  
![](./PICTURES/PICS-ILLUSTR/Cable-RTG.jpg)  

### OpenFlops Floppy Cable  
Using the same components and design than the Motherboard Floppy Cable, this cable connects Rear VGA/Floppy/HDMI Breakout PCB to the OpenFlops “Walker Edition” PCB, at the front of the case.  

*	Length & Design: Connector #1 UP <--- 280 mm ---> Connector #2 DOWN  
![](./PICTURES/PICS-ILLUSTR/Cable-Gotek.jpg)  

### IDE Cable  
This cable connects to the IDE controller of the accelerator board, then to the Slim CD-ROM, before to connect at its other end to the CF-to-IDE Adpater. It is a standard 44 wires 44-Pin flat ribbon cable, with 1.0 mm pitch, and 2.0 mm pitch IDC 44-Pin floppy connectors, crimped at each end and in the middle.  

* Flat Cable: https://www.aliexpress.com/item/1005006263028665.html  
  <sup>44P / 1 Meter  
  </sup>  
* IDC connector (Qty 3): Molex ref. <b>087568-4493</b>
    * Digikey: [WM14344-ND](https://www.digikey.com.au/en/products/detail/molex/0875684493/699270)  
    * Mouser: [538-87568-4493](https://au.mouser.com/ProductDetail/Molex/87568-4493?qs=zSw%2FV05vmENOpmphUkNpPg%3D%3D)  
*	Length & Design: Connector #1 UP <--- 180 mm ---> Connector #2 DOWN <--- 100 mm ---> Connector #3 DOWN  
![](./PICTURES/PICS-ILLUSTR/Cable-IDE.jpg)  

### Amplifier Connect Cable  
This is a 5 wires cable, directly connected to the terminal blocks of the Analogue Amplifier, to supply power, ground, and the audio signals IN to the Amplifier. On its other end, a 5-Pin connector allows to quickly connect and disconnect from the ClockPort & Amp Breakout PCB, when opening of before to close the Walker Case.  

*	Wires: I recommend 22-24G for the 3x Audio signals (White-Black-Red) and 24-28G for the DC power supply (Black-Red) 
*	5-Pin Connector (Qty 1): Molex ref. <b>50-37-5053</b>  
    * Digikey: [WM18875-ND](https://www.digikey.com.au/en/products/detail/molex/0050375053/403513)  
    * Mouser: [538-50-37-5053](https://au.mouser.com/ProductDetail/Molex/50-37-5053?qs=uJX40y%252BSWqiDzEW%252BqN%252BlGA%3D%3D)  
*	Crimped tin pins (Qty 5): Molex ref. <b>08-70-1039</b>  
    * Digikey: [WM18889TR-ND](https://www.digikey.com.au/en/products/detail/molex/0008701039/765268)  
    * Mouser: [538-08-70-1039](https://au.mouser.com/ProductDetail/Molex/08-70-1039?qs=o4r9IV%252BgZWM%252BaRyteQikmA%3D%3D)  
*	Length & Design:  100 mm minimum for the DC Power -/+ (Black GND / Red +12V) and 190 mm minimum for the Audio signals (White L-IN / Black GND / Red R-IN). You can add 100 to 150 mm to those lengths, to be more comfortable when opening of closing the Walker Case.  
![](./PICTURES/PICS-ILLUSTR/Cable-Amplifier.jpg)  


## 18. Putting your Denise Walker Case together...  

:warning: WHEN INSTALLING SCREWS, PLEASE BE GENTLE WITH THE TORQUE USED TO TIGHTEN THEM.  

SCREWS ONLY REQUIRE TO BE BROUGHT TO CONTACT. DO NOT USE EXCESSIVE FORCE. IF SOMETHING DOESN’T GO SMOOTHLY, CHECK THE INSERT, CHECK THE SCREW (ITS LENGTH, THREAD AND DIAMETER), BUT DO NOT FORCE!  

Now... The case is mainly composed by 2 parts:  
*	the <b>MAIN_LOWER_PART</b>, the Bottom Part of the case, on which is installed the Motherboard, the Power Supply, and all the required and specifically designed PCBs (OpenFlops Gotek, Rear Breakout, etc.), and  
*	the <b>MAIN_UPPER_PART</b>, the Top Part of the case, to which are attached the 2x Speakers, the Amplifier, and the different decorative Front Facia possible, which are swappable.  

The 2 parts of the case are locked together by 2x M4 Thumb Screws at the rear of the case, after they have been pre-assembled and secured through the 6x “L-shaped” tabs distributed all around the contact frame.  

The MAIN_UPPER_PART assembly is first dropped in place on the MAIN_LOWER_PART assembly<b><sup>1</sup></b>, and then slid forward, before to be locked in place with the 2x rear screws<b><sup>2</sup></b>.  

![](./PICTURES/PICS-ILLUSTR/Assembly.jpg)  

Before to reach to this final moment and close the DENISE WALKER CASE, here is how we suggest you proceed to the preparation of each sub-assemblies, cables, PCBs and various components that are required to complete this project, before installing them in each part of the case:  


### A) CF-Card (or SD-Card) Bracket Assembly Preparation  
*	CARD_BRACKET_CF: bolt-on the CF-to-IDE Adapter to the bracket (with 4x M2 bolts);  
*	CARD_BRACKET_SD: slide the SD Card Reader Extension inside the bracket.  
![](./PICTURES/PICS-ILLUSTR/CF-Card_SD-Card_Assemblies.jpg)  

### B) PSU_TRANSVERSAL_BRACKET Assembly Preparation  
*	Install 3x M3 Hexagonal Standoffs on the bracket (2x directly on the Brass Inserts available on the bracket, and 1x with the M3 Lock Nut);  
*	Install the [ClockPort & Amp Breakout](#amp-breakout) PCB (with 3x M3 screws - 6 mm long).  
![](./PICTURES/PICS-ILLUSTR/PSU_TRANSVERSAL_BRACKET_Assembly.jpg)  

### C)	MAIN_LOWER_PART Preparation  
* Install the 4x M4 Hexagonal Standoffs at the bottom of the case;  
*	Install the 2x PSU_VERTICAL_BRACKETS (with 2x M3 screws - 8 mm long);  
*	At the front of the case, install the Reset Switch button and the ON/OF Switch button (with their cables lying inside the case);  
* Immediately next to them, install the [OpenFlops “Walker Edition”](#the-openflops-walker-edition) PCB (with 5x M3 screws - 6 mm long);  
* Install the CARD_BRACKET_CF assembly (or the CARD_BRACKET_SD assembly, with 2x M3 screws - 8 mm long).  

![](./PICTURES/PICS-ILLUSTR/Assembly_Step-C.jpg)  

### D)	Slim CD-ROM Installation  
*	Slide the Slim CD-ROM half-way inside its drawer (do not push it to its final position);  
*	Connect the [IDE Cable](#ide-cable)'s 44-Pin short end connector at the back of the Slim CD-ROM drive;  
*	Now push the CD-ROM to its final position;  
*	Install the CD_BRACKET to secure the Slim CD-ROM drive in place (with 2x M3 screws - 8 mm long);  
*	Connect the middle connector of the IDE Cable to the CF-to-IDE Adapter, at the front of the case.  

![](./PICTURES/PICS-ILLUSTR/Assembly_Step-D.jpg)  

### E)	Denise Motherboard Preparation  
* Connect the Internal Audio Cable to the motherboard, to H10, the 3-Pin connector at the rear corner of the card, next to the M4 Screw and to the DB23 Video Port;  
*	Remove the MC68000 CPU and the Denise IC;  
*	Install the [Mega CPU Relocator](#the-mega-cpu-relocator) PCB;  
*	Re-Install the Denise IC on the Mega CPU Relocator PCB;  
* Install the [Floppy Ribbon](#the-floppy-ribbon-PCB) PCB vertically on the on the 34-Pin floppy connector, at the rear of the Denise motherboard, just behind the DB23 Video Port;  
* Next to it, connect the [Motherboard Video Cable](#motherboard-video-cable) to the motherboard, on H1, the shrouded small 10-Pin video connector at the back of the Floppy connector (rear of the card), and connect the other end of the cable to the identical 10-Pin connector on the Floppy Ribbon PCB; 
*	Install your preferred Accelerator Board on the Mega CPU Relocator PCB (TF536 or 68030-TKv2);  
*	Install the [IDE Relocator](#the-ide-relocators) PCB corresponding to your Accelerator Board (TF536 or 68030-TKv2);  
*	Connect the [ClockPort Cable](#clockport-cable) to the Mega CPU Relocator PCB;  
*	<i><b>(optional)</b></i> Install the GBPII+ Mini RTG card on the out-board Zorro II connector of the motherboard, and the [RTG Video Cable](#rtg-video-cable) to it;  
*	<i><b>(optional)</b></i> Install the LAN/NIC card on the in-board Zorro II connector of the motherboard, and the right LAN_FLANGE (_R) to it.  

![](./PICTURES/PICS-ILLUSTR/Assembly_Step-E.jpg)  

### F)	Fan Installation  
*	The NOCTUA fan is mounted under the Denise Motherboard, at the bottom of the case. Check the flow arrow before to attach the fan to the case, as per the manufacturer’s instructions (with the 4x supplied screws, coming with the fan): the arrow must face down, and the cable connectors, should be inside the case;  
*	Connect the [Fan Power Cable](#fan-power-cable) and run the cable along the bottom of the Case for future connection to the Power Supply. Don't miss this step: once the Denise Once the Denise Motherboard will be in place, the fan connector will be impossible to access…  

![](./PICTURES/PICS-ILLUSTR/Assembly_Step-F.jpg)  

### G) Motherboard Installation   
*	Install the Motherboard Assembly inside the MAIN_LOWER_PART, on the 4x Brass Standoffs previously installed (with 4x M4 screws - 6 mm long);  
* Secure the Rear VGA/FLOPPY/HDMI Breakout PCB at the back of the MAIN_LOWER_PART, above the Denise Motherboard, with the 4x Hex Screws from the DB23 Floppy Port and the DB15 VGA Port on the breakout PCB;  
*	Connect the long side of the IDE Cable to the 44-Pin IDE connector of the IDE Relocator PCB of the mounted Accelerator Board;
*	Connect the 8x wires of the ON/OF and Reset Switches to the 6-Pin header at the front of the Denise Motherboard -- the 2x Switches being illuminated, I suggest connecting the 4x wires together on the 2x LED +/- pins, either with a custom piggy-back connection at the rear of the switches (the neatest way), or by using the small 2-to-4 DuPont Splitter Cable on the 2x pins of the motherboard connector;
*	<i><b>(optional)</i></b> Install the Raspberry Pi-Zero for RGB-to-HDMI (components UP!), and connect its HDMI Cable (the mini-HDMI angled connector).  

![](./PICTURES/PICS-ILLUSTR/Assembly_Step-G.jpg)  

### H)	Rear VGA/FLOPPY/HDMI Breakout PCB Installation   
* On the 44-Pin female connector of the Floppy Ribbon PCB, install the [Rear VGA/Floppy/HDMI Breakout](#rear-breakout) PCB, with the DB23 floppy connector, the DB15 VGA connector and the HDMI connector immediately above the I/O connectors at the rear of the motherboard;  
*	Connect the 44-Pin connector at the bottom of the [Rear VGA/Floppy/HDMI Breakout](#rear-breakout) PCB to the vertical Floppy Ribbon PCB coming from the Denise Motherboard;  
*	Secure the PCB at the back of the MAIN_LOWER_PART, above the Denise Motherboard, with the 4x Hex Screws from the DB23 Floppy Port and the DB15 VGA Port on the PCB;  
*	<i><b>(optional)</i></b> Connect the RTG Video Cable to the PCB (20-Pin connector, if the GBPII+ Mini RTG card is installed);  
*	<i><b>(optional)</i></b> Connect the HDMI Cable from the Pi-Zero of the HDMI-to-RGB, if installed, to the PCB (the straight HDMI connector).  

![](./PICTURES/PICS-ILLUSTR/Assembly_Step-H.jpg)  

### J)	PSU Installation  
*	Connect the ClockPort Cable to the back of the ClockPort & Amp Breakout mounted on the PSU_TRANSVERSAL_BRACKET Assembly;
*	Connect the 3-Pin connector of the Motherboard Internal Audio Cable to the ClockPort & Amp Breakout PCB, next to the PSU;  
*	Mount the PSU_TRANSVERSAL_BRACKET Assembly onto the 2x PSU_VERTICAL_BRACKETS (with 2x M3 screws - 8 mm long);  
*	Install the PSU and secure it with the required screws at the back of the case (Screws to be detailed in <b>Section 13</b> - WORK IN PROGRESS);  
*	If you have chosen the Modular PSU, there is no screw at the front to secure the PSU on the bracket. They are not really needed but you can use an electrical plastic tie-wrap to secure the PSU on the bracket (see the slots on the bracket to insert the tie-wrap);  
* Connect the main Power cable to the Denise ATX power connector;
* Use a Molex power connector (or SATA) to connect to the Fan Power Cable;
* Finally, connect all the 4-Pin power connectors (floppy-type) on the various PCBs located in the case:  
    * 1x on the OpenFlops “Walker Edition” PCB, at the front of the case;  
    * 1x on the Rear VGA/Floppy/HDMI Breakout PCB, at the rear of the case;  
    * 1x on the ClockPort & Amp Breakout PCB, next to the PSU;
    * <i><b>(optional)</i></b> 1x on the IDE Relocator PCB, if you are using the TK68030-v2 Accelerator Board.  

![](./PICTURES/PICS-ILLUSTR/Assembly_Step-J.jpg)  

<b>The Bottom Part assembly of the Denise Walker case is now complete, congratulations!</b> 😊  

### K)	MAIN_UPPER_PART Preparation  
*	Present the FACIA you want to install on the MAIN_UPPER_PART;  
*	Install the 3x FACIA_LOCK_PINS inside the Top Part of the case (they should fit in the existing grooves), and attach the FACIA with 3x M3 screws - 8 mm long;  
*	If you have chosen the Official one, with the large Denise Logo: using Cyanoacrylate glue, fix permanently the FACIA_LOGO_DENISE_D, and the 2x FACIA_LOGO_DENISE_E in the appropriate areas of the MAIN_UPPER_PART to complete the FACIA design… An anti-fool design should prevent any mistake here;   
*	If you have chosen the Walker Replica Facia: directly glue the small Floppy bezel and the small CD-ROM bezel replicas in their respective locations, on the FACIA_WALKER_REPLICA.  

![](./PICTURES/PICS-ILLUSTR/Assembly_Step-K.jpg)  

### L)	Speakers Installation  
*	Present the 2x Speakers (to which you have already soldered the +/- power cables) in their respective locations, wires facing down, and bring the SPEAKERS_BACK_PLATES on the other side, inside the Top Part of the case;  
*	The locating round pins will help positioning the SPEAKERS_BACK_PLATES, and a triangle marking, on the part, to be aligned with a triangle marking on the case, will give you the final orientation of the Back Plates;  
*	Once positioned, attach the 2x Speakers with 4x M3 Screws per speaker (8x screws in total - 8-10 mm long);
*	<i><b>(optional)</i></b> You can install the fabrics frame if you prefer to hide the speakers (speaker's fabric mesh can be glued around the frame);

![](./PICTURES/PICS-ILLUSTR/Assembly_Step-L1.jpg)  

* Cut the speakers’ wires to the required length, and connect respectively to the Left and Right output Terminal Blocks, on the Analogue Amplifier;  
* Connect to the appropriate Terminal Blocks of the Analogue Amplifier the 5 individual wires of the [Amplifier Connect Cable](#amplifier-connect-cable);  
* Mount the Analogue Amplifier inside the MAIN_UPPER_PART. Just like the main Switches, the Amplifier is mounted on the front facia by its volume button (with a large nut). There is a locating pin and a matching hole inside the case to ensure the horizontal orientation of the amplifier The PCB can be then secured with 1x M3 screw - 6 mm (which is not very easy to access, I know... My bad...).  

![](./PICTURES/PICS-ILLUSTR/Assembly_Step-L2.jpg)  

<b>The Top Part assembly of the Denise Walker case is now complete, congratulations!</b> 😊  

<b>You can now close the WALKER CASE!</b> 😎  

Just before that, don’t forget to connect the 5-Pin Molex connector (at the lose end of the Amplifier Connect Cable), to the female connector on the ClockPort & Amp Breakout PCB, which is attached to Bottom Part of the case... and don’t forget to disconnect it next time you want to open the case!  

![](./PICTURES/PICS-ILLUSTR/WALKER_Front.jpg)  

## 19. FUTURE IDEAS / IMPROVEMENTS  
Without any priority or order of importance, I have started to record improvement ideas.  
No doubt the list will continue to grow as the development progresses, and during the assembly of the first prototype.  

*	<b>Idea # 2026-001</b> – Re-design the MAIN_BOTTOM_PART to make it “non-board dependant”, and design a separate custom tray (aluminium sheet-metal) to interchange different mini-ITX motherboards in the same case (ALICIA 1200 / DENISE…);  

*	<b>Idea # 2026-002</b> – Reverse the brass insert access to secure the Amplifier inside the MAIN_UPPER_PART;  

*	<b>Idea # 2026-003</b> – Add ON/OFF-switches for LED strips…  

