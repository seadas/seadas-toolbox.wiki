Do you have any tools in SeaDAS which you find you frequently use, but you keep having to spend time snaking through tiers of a organized menu structure to get at them, or you simply keep forgetting where the tools are located.  In this video, I'm going to show you how to make use SeaDAS Toolbars to help you put the tools you need right here where you need them, conveniently accessible at the top of your application.

Hey this is Danny Knowles, one of the designers of SeaDAS here are at NASA, Ocean Ecology Lab, where we help give you science quality satellite data of our planet and give you the tools and resources to process and analyze the data right on your own personal laptops and computers.

SeaDAS GUI Layout (Part 1): Toolbars

So SeaDAS tools can be accessed in several ways, either through the menu, through a text-search query, or through toolbars.  Toolbars are essentially icon clickable shortcuts to the individual tools.  The tools which you see here (displayed by default) are merely what the designers of SeaDAS and the NASA Ocean Ecology lab have selected as the most useful, most commonly used tools that the SeaDAS user might use.  But there's plenty of tools not shown by default and every user is unique.  You may come to have your own favorite or most commonly used tools not shown here, or perhaps some of these default tools are just clutter for you taking up your working space real estate.  So let's dive in and see how the toolbars function and how you might custom tailor your SeaDAS toolbars.

Let's take a look at ENABLEMENT of the individual tool icons

We will start with nothing loaded in the SeaDAS File Manager.  The first thing we might notice is that many of tool icons are greyed out.  This is correct and doesn't indicate that we don't have the tool installed, it simply means that we haven't selected or activated a particular object, be it a file, a band, a View Window, which the tool utilizes and requires.  We see there are a few tools available, for instance Collocation, Mosaic, Reproject.  If we look into these tools we will notice that each of these tools has it's own file input chooser and does not rely on anything already being loaded into or currently selected within SeaDAS.

So let's load in a file in the File Manager window.  By just loading the file, nothing changes in the toolbars.  But let's select the file by clicking on it.  Now we see several toolbar icons have become enabled.  These particular tools require a file to be selected.  These tools do operations to a file.  We could have many files loaded into SeaDAS File Manager, but we need to select which file the tool should operate on.  

Let's double click the file and unwind it's directory and select a band.  For the moment, let's just single click the chlor_a band, we just want to select it, not view it.  Notice that the "Filter Band" tool just became active.  This tool operates on a particular selected band applying a filter to that input band.

Now let's double-click the "chlor_a" band to open a view window.  Now we see almost all the toolbar icons have become enabled.  The ones which just became enabled are tools which act on a View Window.

There's a few lingering disabled tools, but each of these tools will become enabled when the context and scenario is right.


Now let's take a look at the ARRANGEMENT of the toolbars

If we take a closer look at the top of our SeaDAS GUI in the toolbar zone, we can see notice are many little vertical dotted lines.  These are divider lines which separate out individual toolbars.  Each toolbar is a grouping of 1 or more tools.  We can see that if there are too many tools to be displayed then a dropdown menu appears in the toolbar.  We can move and arrange these toolbars however we wish.  To do this, click on the dotted divider line and drag the toolbar sideways to it's new placement.  You can even drag it downwards and start a new toolbar row.  When you close SeaDAS your current toolbar arrangement will be automatically saved and retained the next time you open SeaDAS.

Now let's see how to SHOW/HIDE the toolbars.

Go to Menu > View > Toolbars and we see a rather large listing of toolbars.  Simply select them, or deselect them, and your toolbar zone will be accordingly updated with your toolbar selection.  For a new user, you may wish to temporarily load in all the toolbars and see what's available.  You can hover your mouse over each tool for a tooltip.

So you see, we can have just the toolbars we want and actually use at the top of our application and hide the rest.  

One limitation I will point out, is that although we can show/hide the toolbar grouping of tools, we cannot add or remove the tools within a particular toolbar. But hopefully the toolbar groupings are small enough, and sensible enough, to enable you to have the tools you need without too many extra tools hanging around in your toolbar workspace.

Also important to note is that NOT every tool in SeaDAS has an access point within the one of the toolbars.  Some tools are only found in the Menu or via the text-search tool.

So what happens if we want to RESTORE the toolbars arrangement back to the original default factory settings.  At present there is no GUI based way of doing this, but you can do this if you are familiar with basic command line operations.   Simply open a terminal window and delete the following file: ~/.seadas8/config/Toolbars/Standard.xml.  This file stores all the metadata regarding our toolbar setup preferences.  Once we delete the file, then when we reopen SeaDAS, the toolbars will be back to their default settings.

WRAPUP points and SeaDAS vs SNAP

To wrap things up I'd like to point out that if you are a user of the SNAP application, you will notice that the toolbar arrangement, the toolbar names, what tools are contained in each toolbar, and even many of the icons do differ from SeaDAS.  But the toolbar concept is the same, each toolbar icon points to the same respective tool (although in some cases SeaDAS may have a revised or modified version of the SNAP equivalent tool).

 


Now you should have a good grasp on what SeaDAS toolbars are and how you can use them to customize your SeaDAS application.  




Check the description below of this video for links to the SeaDAS web page and any addendum notes to this video.  YouTube comments are disabled on this channel, but you can seek further help on the SeaDAS user community forum.



