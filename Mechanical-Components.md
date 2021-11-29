# 3D Printing - Wiki Page
<p>
In this page I will explain some parameters I used to 3D printing and why i chose to buy some components instead of 3D printing.

The main components I decided not to be made out of plastic was all the axis and Universal joints since they are cheap and has to resist a lot of torsion and plastic isn't that great at that especially if the lines of the print are coincident to the axis plane.

The gears where all 3D printed except the pinion gear of the motor, this one was bought and has a module of 32DP and 16 teeth.

The 3D printer that I use isn't a very good one nowadays and is from a chinese company but still was able to print with decent quality. Which proves that anyone can print all the components without any special equipment, it just needed to have some special attention to some parameters mainly the first layer speed which helps with the addison of the print and the travel speed since my printer above 40mm/s skipped some steps, sometimes ruining the print.
</p>

My printer is a Alfawise U20 as shown in the next figure.
<p>
<img src="https://github.com/andrefdre/Autonomous_Car/blob/main/Images/3D_Printer.png" width="45%" />
</p>

<p>
The cad files are designed to work with my 3D printer, this means that where it has some press fits like bearings or other mechanical interaction, it was designed with the thought in mind that anything can't be printed exactly like the 3D model, so was added some tolerances found by trial and error which may need some adjusting in those parameters.
</p>
The parameters that I mainly use are this:
<p float="left" align="center">
  <img src="https://github.com/andrefdre/Autonomous_Car/blob/main/Images/3D_parameters_1.png" width="45%" />
  <img src="https://github.com/andrefdre/Autonomous_Car/blob/main/Images/3D_parameters_2.png" width="45%" /> 
</p>
<p>
The main parameters that needs special attention or editing at all are the layer height and the infill density depending of the component and its functionality.
For the components that needed a mechanical fit I used 0.1mm in layer height while the rest I used 0.2mm.
In the infill density for most of the components I used 50% infill while for gears I used a little bit more. In insight now I would probably use less infill in general since was cheaper and wasn't needed except for gears and some more brittle components.   
</p>