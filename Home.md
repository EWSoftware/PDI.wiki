Welcome to the EWSoftware Personal Data Interchange Library project developer Wiki.

## System Requirements
In order to use the EWSofware Personal Data Interchange Library you will need Visual Studio 2010 or later.

In order to build the source code you will need the following tools:

* Required:
  - Visual Studio 2010 SP1 or later.  Required to build the projects for the library and demos.
* Optional:
  - Sandcastle Help File Builder (http://SHFB.CodePlex.com).  Used to build the help file.

## Folder Layout
*Demos* - This folder contains Windows Forms and website demos in C# and VB.NET.

*Deployment* - This folder contains the deployment resources (the libraries and help file resulting from the build).

*Doc* - This folder contains the documentation project for the library.

*NuGet* - This folder contains the files used to generate the NuGet packages.

*PDIFiles* - This folder contains an assortment of example PDI data files used for testing.

*Source* - This folder contains the source code for the PDI library projects.

## Building the Projects
To build the projects, open the solution files (_\*.sln_) in each of the *Source\\* (required), *Doc\\*
(optional), and *Demos\\* folders and build them.  You can also run the *MasterBuild.bat* script from a command
prompt to build the projects.
