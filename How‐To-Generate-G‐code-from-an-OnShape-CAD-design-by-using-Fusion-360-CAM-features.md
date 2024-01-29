# How-To Genreate G-Code from an OnShape CAD design using Fusion 360

## Why are we doing this

Many of the CAD designs we do are for parts or components of the FRC robot.  This year (2024) we are using OnShape as our online CAD design tool.

These CAD designs can be manufactured by 3D-printing, laser cutting, or CNC milling, if they are converted into the proper type of file to be used by the specific manufacturing machine, but of course every manufacturing machine needs different customized instructions for each specific device.

Some years ago, the FRC Team 830 RatPack purchased its own CNC milling machine, an OmioCNC machine with a Mach3 controller.
 
Additionally, by being hosted by and working in the Huron PLTW classroom, the RatPack team has access to use the laser cutter, a number of 3D-printers (Stratasys, MakerBot), and other power tools that aid in the construction and manufacture of robots and FRC game pieces.

## What is G-code and why do we need it?

Most automated Computer-Aided Manufacturing (CAM) devices will accept files containing manufacturing instructions in a format called `G-code` (the `G` is short for Geometry).
* https://en.wikipedia.org/wiki/G-code
* https://howtomechatronics.com/tutorials/g-code-explained-list-of-most-important-g-code-commands/

We cannot (yet) generate `G-Code` directly from OnShape ... so ...
* We currently generate the CAM CNC toolpath and G-code for the Mach-3/OmioCNC using AutoDesk Fusion 360 CAM features

These 2 links provide some reasonably verbose instructions (with screenshots), about how to generate a milling toolpath and G-code from Fusion 360:
* https://support.bantamtools.com/hc/en-us/articles/360059977453-Fusion-360-Workflows-Basic-CAM-Templates
* https://wikis.utexas.edu/display/SOAdigitech/CNC+%7C+2D+Milling+In+Fusion360


## FRC Team Steps to generate G-code
### Import your design file
* export part/assembly from OnShape to .DXF or .STEP file so it can be imported into Fusion 360
* import/open your .DXF/.STEP file into Fusion 360

### Setup the CNC tool templates for use
* switch from *DESIGN* mode to *MANUFACTURE* mode
* import the CNC tool/materials template into the Template Library (if not already there)
   * select one or more of the materials template `.xml` files from Google Drive [RatPack Robotics 830] shared folder
   * _/RatPack Robotics 830/RartPack Multi-Year documents/OmioCNC/_
   * download the `.xml` files 


### Setup  
* select the proper orientation for the part to be milled
   * Z-axis oriented _UP_ in the same direction of the milling tool
   * Y-axis oriented lengthwise along the milling table surface
   * X-axis oriented laterally into the image/screen matching the milling table surface 

