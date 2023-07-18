<html>
<head><title>KiCAD 6.0.x Workflow</title>
<style>
body {
  color:white;
  background-color:black;
  font-family:verdana;
}
code {
  white-space: nowrap;
  font-weight: bold;
}
span.nowrap {
  white-space: nowrap;
}
</style>
</head>
<body>
To convert from Gerbers with KiCAD 6.x, the stages of the process are as follows:
<ol>
<li>Load the Gerbers into KiCAD (<code>Tools &mdash;> Gerber Viewer</code> and then <code>File &mdash;> Open Zip Archive File...</code>) and convert them to a PCB project (<code>File &mdash;> Export to PCB Editor...</code>). Save this project and use it a reference for the new project in #2 below.  This will allow you to copy/paste info between projects.  Not all PCB layers will be accessible if this is used as the main project.</li>
<li><ol type="a"><li>Start a new blank Project called {Project_Name} (Example: Nabu-Bus-LED) and build a Schematic based on the Gerber project.</li>
<li>Configure the Schematic sheet info via <code>File &mdash;> Page Settings...</code> (Do this in the PCB too when the time comes).  Select the appropriate paper size if necessary in the top left (For most projects, A4 is fine).</li>
<li>I typically set my grid spacing to 2.54mm/1.27mm and have everything snap to grid (same goes for PCB).  I like to lay out the Schematic to be roughtly representative of where things get put on the PCB, but this is not necessary.</li>
<li>Place symbols as needed.  KiCAD has a pretty good default library.  Sometimes symbols/components are hard to find.  But if you find any symbols lacking, you can create/modify your own with the Symbol Editor or look at 3a below.</li>
<li>Connect wires from components together via Net labels (or Global Labels when necessary if this is a multi sheet schematic).</li></ol></li>
<li><ol type="a"><li>Download any custom Schematic symbols (check DigiKey) as needed and then create a text file called {Project_Name}.kicad_sym with a text editor and put the contents of any custom KiCAD 6.x symbols into there.  If it is not a stock KiCAD schematic symbol, it should be stored here in the project.</li>
<li>Download any custom PCB footprints (check DigiKey) and put them into a directory called {Project_Name}.pretty/ (1 footprint per file).  They will have the <code>.kicad_mod</code> file extension.  I personally think that KiCAD's Schematic library is better than the Footprint library.  If it is not a stock KiCAD footprint component, it should be stored here in the project.</li>
<li>Download any custom 3D Models (check DigiKey) related to the footprints above into a directory called {Project_Name}.3dshapes/ (Either .step or .wrl).  If it is not a stock KiCAD 3D model, it should be stored here in the project.</li>
<li>Make sure 3a and 3b are added to the Project specific paths via <code>Preferences &mdash;> Manage Symbol Libraries...</code> and <code>Preferences &mdash;> Manage Footprint Libraries...</code> respectively from within the Project window.  In the resulting dialog there are "Global Libraries" (the default tab) and "Project Specific Libraries".  Add custom project lib locations to the 2nd tab and make them relative to the project folder. Example: <code>${KIPRJMOD}/{Project_Name}.kicad_sym</code> and <code>${KIPRJMOD}/{Project_Name}.pretty</code>.</li></ol></li>
<li>Assign PCB footprints in the Schematic via <code>Tools &mdash;> Edit Symbol Fields...</code> as well as Datasheet (URL or local file in {Project_Name}/docs/), (part) Description, Digi-Key_PN, LCSC (part number), MPN (Manufacturer Part number), and Manufacturer fields.  This will help with building the BOM later.</li>
<li>Run the Electrical Rules checker via <code>Inspect &mdash;> Electrical Rules Checker</code> from within the Schematic.  Fix all of the issues as much as possible with Errors being the most important.</li>
<li>Generate the PDF Schematic via <code>File &mdash;> Plot... &mdash;> Plot All Pages</code>.</li>
<li>Generate PCB with <code>Tools &mdash;> Update PCB from Schematic...</code>.  Click somewhere off to the side of the PCB sheet to set down all PCB component footprints.  Reorganize/move PCB Footprint locations according to how you see fit, that includes rotatons and mirror flips.  Try to keep in mind how traces will need to be routed.</li>
<li>Route all traces manually.  KiCAD has some pretty sane defaults for trace width.  DO NOT copy trace routes from the Gerber project.  In my experience, many of the traces overlap footprints that should not be connected.  An auto router is available as a 3rd party project but it is not recommended.</li>
<li>Here is a breakdown of some of the layers and their meaning (as best as I understand them) where F.* represents the top layer version, B.* represents the bottom layer version and more layers can exist in between these too with similar designators:
<ul><li>F.Cu: Top copper layer.  This is where all pads and copper traces go.
<li>F.Silkscreen: Top Layer of informational text and diagrams where all of the optional text and label descriptions go.</li>
<li>Edge.Cuts: This is where the edges of the PCB.  You can use irregular shapes too!</li>
<li>Margin & F.Courtyard: Outer boundaries of physical component that can exist beyond the footprint.</li>
<li>F.Fab: Information for the Fab house; Not printed to the PCB.</li></ul></li>
<li>Place a filled zone across your entire PCB sheet via <code>Place &mdash;> Add Filled Zone</code>.  It is recommended to use this as your ground plane and assign it the GND net.  I tend to do this for both the F.Cu and B.Cu layers.  Also place Grid Origin and Drill Origin in the bottom left corner of your Edge.Cuts layer lines via <code>Place &mdash;> Grid Origin</code> and <code>Place &mdash;> Drill/Place File Origin</code> menu options.  If you are working with SMD parts, please place at least one Fiducial near one of the corners of the board on the same side as the SMD components.   If something needs to exist only on the PCB and not the schematic, there are options for that on a per component footprint basis called <code>Not in schematic</code> and/or <code>Exclude from BOM</code>.  A fiducial is one such component and mounting holes are another.</li>
<li>Once you are confident that you are done with the PCB, run the Design Rules Checker via <code>Inspect &mdash;> Design Rules Checker</code>.  As with the Electrical Rules Checker, fix all of the issues as much as possible with Errors being the most important.  Keep the PCB and Schematic in sync.</li>
<li>Once you are confident in your overall design with both the PCB and schematic and have completed all of the above, it is time to prepare to send it to a fab house.  You can send it to any fab house of your choice.  Keep in mind each fab house has different rules to follow about gerbers, etc.  Be sure to look up that information first and alter the project accordingly.</li>
<li>I personally use the JLCPCB fab house (not sponsored) and a plug-in that makes sure to follow all of the main fab house rules available from: https://github.com/Bouni/kicad-jlcpcb-tools.  From within the PCB run <code>Tools &mdash;> External Plugins &mdash;> JLCPCB Tools</code>.  Look over all of the different components and make sure the proper LCSC part numbers are shown as well as all other data.  Once you are done with this, click on the <code>Generate fabrication files</code> button in the top left corner to generate the Gerbers, Drill targets, BOM, and Component placement files.  When on JLCPCBs web site, you will need to know where the files are stored to upload.  The Gerber files are in {Project_Name}/jlcpcb/production_files/GERBER-{Project_Name}.zip; The BOM is in {Project_Name}/jlcpcb/production_files/BOM-{Project_Name}.csv; The Component placement is in {Project_Name}/jlcpcb/production_files/CPL-{Project_Name}.csv.</li>
<li><ol type="a"><li>If you need to generaate gerbers, etc. for a different fab house then you will need to do the following: Go into <code>File &mdash;> Fabrication Outputs &mdash;> Gerbers (.gbr)...</code>.  I recommend putting them into a subfolder of {Project_Name}/gerbers/ to keep everything together and to make it easier to zip up all of the relevant files.  Here is where will turn features on or off depending on your fab house requrements.  Before you hit the <code>Plot</code> button, be sure to hit the <code>Generate Drill Files...</code> button first.  Another dialog should come up.  Hit the <code>Generate Map File</code> button then hit the <code>Generate Drill File</code> button and close that window. Now it is safe to hit the <code>Plot</code> button.</li>
<li>Generate the BOM via <code>File &mdash;> Fabrication Outputs &mdash;> BOM...</code>. Be sure to follow your fab house requirements.  There are many other ways a BOM can be generated as well.  You may want to generate a BOM in different formats besides the one for the fab house.</li>
<li>Generate the Component position files via <code>File &mdash;> Fabrication Outputs &mdash;> Component Placement (.pos)...</code>. Be sure to follow your fab house requirements.</li>
<li>Generate picture of PCB 3D render.  From the PCB window, <code>View &mdash;> 3D Viewer</code>.  Once within the 3D Viewer adjust the view however you wish (zoom, orthographic, rotation, etc) and then <code>File &mdash;> Export Current View as PNG...</code>; Save as {Project_Name}.png in the project folder.</li></ol></li>
<li>(Optional) Prepare your project to be shared on Github or the like.</li>
<ol type="a"><li>Create you Github repo on Github's website.</li>
<li>Check out your recently created repo via SSH to a folder of your choosing on your local computer.</li>
<li><code>git add</code> the following files: {Project_Name}.3dshapes/ (custom 3D models used in PCB render), {Project_Name}.pretty/ (custom footprints used in PCB), {Project_Name}/jlcpcb/project.db (optional if not using JLCPCB plugin), {Project_Name}.kicad_pcb, {Project_Name}.kicad_pro (main project file), {Project_Name}.kicad_sch, {Project_Name}.kicad_sym (optional if no custom schematic symbols were used), {Project_Name}.pdf (schematic plot), and {Project_Name}.png (PCB 3D render).  The rest of the other KiCAD generated files can be ignored (this includes the gerbers, IMHO).</li>
<li>Files to ignore (add to .gitignore each on their own line if desired): <span class="nowrap">*~</span>, <span class="nowrap">*.bak</span>, <span class="nowrap">*-bak</span>, <span class="nowrap">*_old</span>, <span class="nowrap">*-backups/</span>, <span class="nowrap">*.kicad_prl</span>, <span class="nowrap">_autosave*</span>, <span class="nowrap">fp-info-cache</span>, <span class="nowrap">fp-lib-table</span>, <span class="nowrap">sym-lib-table</span>, <span class="nowrap">*.gbr</span>, <span class="nowrap">*.drl</span>, <span class="nowrap">jlcpcb/gerber/*</span>, <span class="nowrap">jlcpcb/production_files/*</span>; <code>git add .gitignore</code> if .gitignore was created.</li>
<li>Use git status to check to see if there are any other files to add or not add to the git repository (such as alternate BOMs or utility scripts).  If a file was mistakenly added, use <code>git restore &mdash;staged {file}</code> to remove said file before going onto the next step.</li>
<li><code>git commit</code> the changes and provide an appropriate comment.</li>
<li><code>git push</code> to send your changes back to Github.</li></ol>
<li>(optional) Send your gerbers, etc off to the fab house of your choice and enjoy your physical project afterwards.</li></ol> THE END<br />


</body>
</html>