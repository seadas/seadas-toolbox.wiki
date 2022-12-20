TBD


# VIDEO SCRIPT

## WHY THE USER WOULD WANT TO VIEW THIS VIDEO

Are there geophysical products you would like to have in a level-2 file, which are NOT in the standard level-2 NASA OB.DAAC files?  Would you prefer certain level-2 flags be fine-tuned based on less aggressive or even more aggressive thresholds?  Would you perhaps prefer a different atmospheric correction algorithm be applied, or even no atmospheric correction be applied at all?  In this video I'm going to show you how you can do all this and more by using the SeaDAS level-2 processing tools.


## WHO WE ARE

Hey this is Danny, one of the designers of SeaDAS here are at the NASA, Ocean Ecology Lab, where we give you science quality data of our planet and give you the tools you need to process and analyze the data right on your own personal laptops and computers.


## FEATURE OVERVIEW and ADDED POINTS ON HOW THIS WILL HELP THE USER

The heart and soul of SeaDAS is it's capability to process level1 (or raw) data files of any number of satellite missions (each of which have their own unique data formats) into uniform format level-2 files which contain geophysical products and quality control flags.  The level-2 files available on the NASA OB.DAAC are in fact created by the same software contained in SeaDAS, the same atmospheric correction, the same algorithms, the same processing options.  In this video I will get you started, or better informed, on processing files to level-2 and give you some insight into the multitude of geophysical products and processing options available to you in SeaDAS.  








## CONTENT
The SeaDAS tool which creates the level-2 files is called "l2gen" or "level2 gen" short for "Level-2 file generator".  You can access this through the "SeaDAS Toolbox Menu" under "SeaDAS Processors > l2gen".  Let's open it.  

## parfile
Let's start in the "Main" tab.  The essential field of this GUI is called the "parfile".  Basically the whole job of this GUI, and all the tabs, and selectors, and checkboxes buried throughout all these tabs is to create a "parfile", short for parameter file.  When you click "Run", this GUI writes the contents of this parfile textfield into a physical file and runs l2gen with all the criteria in the parfile.



## ifile, geofile, ofile
This GUI is dynamically built based on your input file so the first thing you need to do is select your input file.  The input file let's SeaDAS know which mission you are processing as each mission has unique features and defaults.  For this video we will use MODIS Aqua to demonstrate.  Let's load the input files, which for AQUA is a level-1B file and also geofile.  You can see the video on processing AQUA for more on how to create these mission specific input files.  Some missions need geofiles, others don't.

We see that the ofile textfields, as well as the geofile textfields have been automatically created based on a pre-defined naming convention.  We see the l2prod field has been set, we will get to that one shortly.

You can change the "ofile" name if you prefer, either in the ofile textfield or in the parfile textfield.  If we change it in the parfile textfile, we can then click the "Apply" button to have our change "Applied" throughout the GUI.  You'll notice that the ofile textfield now reflects my new filename choice.  Clicking the "Apply" button is NOT required to run this, and in fact whenever I click another area of the GUI outside of the textfield which I'm editing, the changes are automatically applied.  This "Apply" button is just a convenience feature so you can see the GUI synced up with your latest field entry.

## get_ancillary















  SeaDAS (when run in default mode) applies the same atmospheric correction, the same algorithms, the same processing options, to create the same level-2 files as those available on the OB.DAAC.  But you are not limited to the default settings, and i 


## WRAPUP

So that's the core concepts of processing satellite data to level-2 in SeaDAS.  Each mission DOES have it's own unique features and unique workflow through SeaDAS, so in future videos, we will go over how to process each specific mission (be it MODIS, VIIRS, HawkEye, OCI-PACE, etc.).  

Check the description below of this video for links to the SeaDAS web page and any addendum notes to this video which we may add subsequent to the publication of this video.  YouTube comments are disabled on this channel, but you can seek further help and report any issues on the SeaDAS user community forum.  Click subscribe and the notification bell to stay informed as we will be releasing new video content on this channel.


### 
EXTRA NOTES
In future videos, I will show you the workflow of how to process each specific mission (be it MODIS, VIIRS, HawkEye, OCI-PACE, etc.) to level2 as each mission has it's own unique features and workflow through SeaDAS.  But stick around to the end of this video, as much of what we will go over here is what's common across all the missions and won't be repeated in the mission specific videos.






I will point out, that NOT every tool available in SeaDAS has an access point within the one of the toolbars.  Some tools are ONLY found in the Menu or via the text-search tool.  Also if you are a user of the SNAP application, you will notice that the toolbar arrangement, the toolbar names, what tools are contained in each toolbar, and even many of the icons do differ from SeaDAS settings.  But the toolbar concept is the same.  Now you should have a good grasp on what SeaDAS toolbars are and how you can use them to customize your SeaDAS application.  

Check the description below of this video for links to the SeaDAS web page and any addendum notes to this video which we may add subsequent to the publication of this video.  YouTube comments are disabled on this channel, but you can seek further help and report any issues on the SeaDAS user community forum.  Click subscribe and the notification bell to stay informed as we will be releasing new video content on this channel.


# YouTube Title and Decription

## Video Title  
SeaDAS Tutorial Series: Toolbars

## Video Description:
This video shows how to use SeaDAS Toolbars and fully customize them to put the tools you need right where you need them, conveniently accessible at the top of your application.

SeaDAS Version (as of this video): 8.3.0

SeaDAS Website: https://seadas.gsfc.nasa.gov

NASA Ocean Color Website: https://oceancolor.gsfc.nasa.gov


Video Addendum (Jan 4, 2023): Possible minor bug scenarios (as of SeaDAS 8.3.0):

1. If you drag around a lot of toolbars, it is possible you can experience a quirky screen repaint issue where your toolbars seemly disappear.  They are actually still there, just drag around any toolbar and everything will refresh or you can close and reopen SeaDAS and everything will be refreshed.

2. If you drag a toolbar to create a new row and you then use the "Customize" tool such that you empty out that toolbar causing it to delete, it may still have a phantom indicator that it still occupies the row, possibly causing an empty toolbar row.  The rows are managed in the file ~/.seadas8/config/Toolbars/Standard.xml so you can fix this scenario by closing SeaDAS and editing this file accordingly.

