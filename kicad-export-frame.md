# How to export a frame from Kicad?

If you created a Kicad project for a new Hellen-One Frame and didn't use any existing projects as a template, then you'll need these instuctions to setup Kicad properly.

First of all, let's use the name "gerber" for the folder to store all exported files, including gerber and NC drill files, schematics in PDF, BOM and CPL in csv, and 3D component models in VRML (WRL).

1. Open the schematics editor and specify the schematics export settings (File->Plot) as follows:

![x](images/kicad_export_schematic.png)

Please notice the "gerber" folder name.
Press "Plot All Pages" to save the schematics in PDF file inside "gerber" folder.

2. Also add a new field to the script list for BOM export settings (Tools->Generate BOM...):

![x](images/kicad_export_bom.png)

It's important to specify the correct path to the Hellen One folder containing the existing python script (which will be used to export BOM in the specific format).
You can use the relative path to your project folder, as shown on the screenshot. Also please notice the "gerber" folder name in the parameters of the script.
Press "Generate" to create a BOM file in that folder.

3. Then open the PCB editor and set the Gerber export settings (File->Fabrication Outputs->Gerbers...):

![x](images/kicad_export_gerber.png)

Press "Plot" to save the gerber files.

4. Also check Drill settings and generate the files (File->Fabrication Outputs->Drill Files...):

![x](images/kicad_export_drill.png)

Press "Generate Drill File".

5. Then change the "Component Placement" settings and generate the CPL files (File->Fabrication Outputs->Component Placement...):

![x](images/kicad_export_cpl.png)

Press "Generate Position File" to save the CPL file in .csv format.

6. Finally, open the VRML export settings (File->Export->VRML...):

![x](images/kicad_export_vrml.png)

Make sure to specify the correct file path to the gerber/hellenXXXyyy.wrl (the file name should already match the frame name, you should just specify the "gerber" folder to store the file).

7. Take a look inside the "gerber" folder. You should see the following file list:

![x](images/kicad_export_files.png)

The real file names in your folder should match the name of your frame project (.gbrjob file is optional).


