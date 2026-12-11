<p align="center">
  <img src="https://img.shields.io/badge/REVIT%20API-2021--27-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/PLATFORM-WINDOWS-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/.NET-4.8-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/.NET-8-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/.NET-10-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/LICENSE-AGPL%20v3-blue?style=for-the-badge">
</p>

<p> <br> </p>

# <img src="https://drive.google.com/thumbnail?id=1SozQZWbn2irOZRCb7VGPOQ11ZCgmX4zt"> 
agn Niederberghaus &amp; Partner GmbH - agn|apps - software@agn.de <br> 
<br>
ifc2room makes it possible to read architectural rooms (in the form of levels, room geometries, <br>
room numbers and room names) from an Ifc file and transfers them to a desired Autodesk® Revit® file. <br>
The primary target group for ifc2room are mechanical and electrical engineers who use Revit themselves <br>
but are provided with the architectural models as Ifc files in openBIM projects. <br>
In order to generate the required MEP rooms in Revit, <br>
the HVAC engineers need a valid data set in the form of Revit architecture rooms.
This is exactly what ifc2room provides on the basis of Ifc files.


## Installation
ifc2room is distributed as an Autodesk app bundle (Revit 2021 to 2027 in one package). There is no installer.

1.) Close Revit. <br>
2.) Download the folder `installer/agn-apps_ifc2room.bundle` from this repository
(e.g. via "Code" > "Download ZIP" and extract it). <br>
3.) Copy the complete folder `agn-apps_ifc2room.bundle` into one of these locations: <br>
· for the current user only: `%APPDATA%\Autodesk\ApplicationPlugins\` <br>
· for all users of the computer (administrator rights required): `C:\ProgramData\Autodesk\ApplicationPlugins\` <br>
The result must look like `...\ApplicationPlugins\agn-apps_ifc2room.bundle\PackageContents.xml`.
Do not nest the folder twice (`agn-apps_ifc2room.bundle\agn-apps_ifc2room.bundle`). <br>
4.) Start Revit. Revit picks the matching version from the bundle automatically.
When you start Revit for the first time, you will be prompted to load the tool once or permanently.
Please confirm your selection. <br>

To update, close Revit and replace the folder with the new one.
To uninstall, close Revit and delete the folder `agn-apps_ifc2room.bundle` from `ApplicationPlugins`.

## Usage Instructions
1.) Open an empty Revit file (version 2021, 2022, 2023, 2024, 2025, 2026, 2027). <br>
Caution: The app deletes all levels (and the associated views) from the underlying Revit file and <br>
then creates new levels based on the Ifc file. <br>
2.) Start the program. <br>
3.) Selection of the Ifc file to be read (Double click in text field). <br>
4.) Selection of the Revit view type, which shall be the basis for the rooms. <br>
5.) Press "Start". <br>
<a href="https://youtu.be/4QLh4xoo99A">Help Video</a> <br>

## Known Limitations
· Only one architectural model per Ifc file (no merged Ifc files) <br>
· Revit spaces should not be exported as IfcSpace, otherwise they will overlay the rooms. <br>
· Due to Revit's own geometric minimum tolerances, inaccuracies within the Ifc file may cause <br>
problems with the IfcSpaces to be converted. This would have corresponding consequences for
the Revit Rooms to be generated. To compensate for this Revit-side deficit, Ifc2Room identifies
these spaces, calculates the error and documents the respective spaces in the log file. At the end
of the program run, Ifc2Room lists the converted, the unconverted and the over-calculated rooms
for checking purposes.

## Author
<img src="https://drive.google.com/thumbnail?id=1Xs3aP3BvUqV2PQ8xz7s5uGdH_oR0kNrd">

## License
This sample is licensed under the terms of the [AGPL-3.0 License](https://opensource.org/licenses/GPL-3.0). Please see the [LICENSE](https://github.com/agn-DS/ifc2room/blob/main/LICENSE) file for full details. <br>
<br>
Our app uses the Xbim-Library, so there outstanding work shouldn't be unrecognized:<br>
Lockley, S., Benghi, C., Černý M., 2017. Xbim.Essentials: a library for interoperable building information applications. Journal of Open Source Software, 2(20), 473, https://doi.org/10.21105/joss.00473
