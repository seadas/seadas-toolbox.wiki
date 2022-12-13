Do you have any tools in SeaDAS which you find you need to frequently use, but you keep having to spend time snaking through tiers of a organized menu structure to get at them, or you simply keep forgetting where they are located.  In this video, I'm going to show you how to make use SeaDAS Toolbars to help you put the tools you need right here where you need them, conveniently accessible at the top of your application.

Hey this is Danny Knowles, one of the designers of SeaDAS here are at NASA, Ocean Ecology Lab, where we help give you science quality satellite data of our planet and give you the tools and resources to process, understand and analyze the data right on your own personal laptops and work computers.

SeaDAS GUI Layout (Part 1): Toolbars

SeaDAS tools can be accessed in several ways, either through the menu, through a text-search query, or through toolbars.  Toolbars (located up here) are essentially icon clickable shortcuts to the individual tools.  The tools which you see here (displayed by default) are merely what the designers of SeaDAS and the NASA Ocean Ecology lab have selected as the most useful, most commonly used tools that the SeaDAS user might use.  But there's plenty of tools not shown by default and every user is unique.  You may come to have your own favorite or most commonly used tools not shown here, or perhaps some of these default tools are just clutter for you taking up your working space real estate.  So let's dive in and see how the toolbars function and how you might custom tailor your SeaDAS toolbars.

Let's take a look at ENABLEMENT of the individual tool icons

We will start with nothing loaded in the SeaDAS File Manager.  The first thing we might notice is that many of tool icons are greyed out.  This is correct and doesn't indicate that we don't have the tool installed, it simply means that we haven't selected or activated a particular object, be it a file, a band, a View Window, which the tool utilizes and requires.  We see there are a few tools available, for instance Collocation, Mosaic, Reproject.  If we look into these tools we will notice that each of these tools has it's own file input chooser and does not rely on anything already being loaded into or currently selected within SeaDAS.

So let's load in a file in the File Manager window.  By just loading the file, nothing changes in the toolbars.  But let's select the file by clicking on it.  Now we see several toolbar icons have become enabled.  These particular tools require a file to be selected.  These tools do operations to a file.  We could have many files loaded into SeaDAS File Manager, but we need to select which file the tool should operate on.  

Let's double click the file and unwind it's directory and select a band.  For the moment, let's just single click the chlor_a band, we just want to select it, not view it.  Notice that the "Filter Band" tool just became active.  This tool operates on a particular selected band applying a filter to that input band.

Now let's double-click the "chlor_a" band to open a view window.  Now we see almost all the toolbar icons have become enabled.  The ones which just became enabled are tools which act on a View Window.

There's a few lingering disabled tools, but each of these tools will become enabled when the context and scenario is right.


Now let's take a look at the ARRANGEMENT of the toolbars

If we take a closer look at the top of our SeaDAS GUI in the toolbar zone, we can see notice are many little vertical dotted lines.  These are divider lines which separate out the individual toolbars.  Each toolbar is a grouping of 1 or more tools.  We can see that if there are too many tools to be displayed then a dropdown menu appears in the toolbar.  We can move and arrange these toolbars however we wish.  To do this, click on the dotted divider line and drag the toolbar sideways to it's new placement.  You can even drag it downwards and start a new toolbar row.  When you close SeaDAS and reopen SeaDAS, your new toolbar arrangement will be retained.

Now let's see how to SHOW/HIDE the toolbars.

Go to Menu > View > Toolbars and we see a rather large listing of toolbars.  Just select them, or deselect them, and your toolbar zone will be accordingly updated with your toolbar selection.  For a new user, you may wish to temporarily load in all the toolbars and see what's available.  You can hover your mouse over each tool for a tooltip.

RESTORE the toolbars to factory settings

Now that we've loaded the whole mess toolbars into SeaDAS, we are faced with the situation that SeaDAS remembers and saves this setting.  So if for some reason you wish to go back to the factory settings of the toolbar display, which toolbars are displayed and in what order, there is a way.  But it does need to be done in a command line terminal.   To do this, we need to close SeaDAS and then delete the following file: /.seadas8/config/Toolbars/Standard.xml.  This file stores all the metadata regarding our toolbar setup preferences.  Once we delete the file, then when we reopen SeaDAS, the toolbars will be back to their default settings.

WRAPUP points and SeaDAS vs SNAP

Okay now you should have a good grasp on what toolbars are and how you can customize your SeaDAS application with them.  One thing to point out is that although we can move around the toolbar grouping of tools, we cannot rearrange the tools within a particular toolbar.  Also, if you are a SNAP user, you will notice that the toolbar arrangement, the toolbar names, what tools are contained in each toolbar, and even many of the icons do differ from SeaDAS.  But the toolbar concept is the same, and for the most part, each toolbar icon points to the same respective tool (although in some cases SeaDAS may have a revised or modified version of the SNAP equivalent tool).



* Not every tool in SeaDAS has an access point within the one of the toolbars.  Some tools are only found in the Menu or via the text-search tool.

* Check description below of this video for links to the SeaDAS web page and the help forum and any addendum notes.



