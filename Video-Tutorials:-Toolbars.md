Do you have any tools in SeaDAS which you frequently use, but you keep having to navigate through tiers of a menu dropdowns to get at them, or you simply keep forgetting where the tools are located.  In this video, I'm going to show you how to use SeaDAS Toolbars and fully customize them to help you put the tools you need right where you need them, conveniently accessible at the top of your application.

Hey this is Danny, one of the designers of SeaDAS here are at NASA, Ocean Ecology Lab, where we help give you science quality satellite data of our planet and give you the tools and resources you need to process and analyze the data right on your own personal laptops and computers.

So SeaDAS tools can be accessed in several ways, either through the menu, through a text-search query, or through toolbars.  Toolbars are essentially groupings of icon clickable shortcuts to the individual tools.  The tools which you see here (displayed by default) are merely what the designers of SeaDAS have selected as the most commonly used tools for the general SeaDAS user.  But there's plenty of tools NOT displayed by default and every user IS unique.  You may come to have your own favorite or most commonly used tools not shown here, or perhaps some of these default tools are just clutter for you taking up your working space real estate.  So let's dive in and see how the toolbars function and if you stick around to the end of the video I'm going to show you how you can create your own PERSONAL customized toolbars.


TOOLBAR TOOLTIPS

So each tool has an icon indicating the tool, and if you hover over the icon you can see the tooltips telling you which tool it is.  

TOOLBAR ARRANGEMENT

If we take a closer look, we notice little vertical dotted lines.  These are divider lines which separate out the individual toolbar groupings.  If we click and hold the line, we can drag the toolbar to a new location, we can even drag it downwards and start a new toolbar row.

Before we go too much farther, I will point out that SeaDAS WILL remember your latest toolbar arrangement and if you close and reopen SeaDAS it will retain your most recent toolbar arrangement.  You can reset the toolbars back to their factory specs as I will show you later in this video.


TOOLBAR SHOW/HIDE

As I mentioned there are other toolbars NOT shown by default.  To get at these we can go to the Menu > View > Toolbars and we see a rather large listing of toolbars which we can toggle ON/OFF.  However a quicker access to this feature is to just right-click in the toolbar zone and we get this menu.  So let's turn on a couple and turn off a couple of toolbars and move them around a little bit.


NO TOOLBARS
I will point out that you can in fact turn off ALL the toolbars and completely clearup this area as useable real estate.  This is kinda nice, But then you would need to access your tools through the Menu or text-search feature, so I prefer the toolbars.


RESETTING the TOOLBARS
Now that we've blown away the toolbars, let's go ahead and reset them to their original factory setup.  To do this, just right-click in the toolbar zone, and select "Reset Toolbars" and we are back.


TOOLBAR TOOL ENABLEMENT

Okay you might ask yourself "Well why are some of my toolbar tool icons greyed out?"  This simply means that we haven't selected or activated a particular object, be it a file, a band, a View Window, or some other condition which the tool utilizes and requires.  

Let me illustrate how this works.  I have 2 files loaded with no image view window open.  Let me deselect the file and now I have nothing selected.  Almost everything is greyed out.  We do see a few tools available.  These particular tools are very stand-alone and don't rely on anything being currently loaded into SeaDAS.

Now let's select a file (by clicking on it).  We see more toolbar icons have become enabled.  These tools operate on a file loaded into SeaDAS.  By selecting the file, I tell SeaDAS which file the tool will be operating on.

Let's double click the file and unwind it's directory and select the chlor_a band.  Notice that the "Filter Band" tool just became active.  This tool operates on a particular selected band applying a filter to that input band.

Now let's double-click the "chlor_a" band to open a View Window.  NOW we see almost all the toolbar icons have become enabled.  The ones which just became enabled are tools which act on a View Window.

There ARE a few lingering disabled tools, but each of these tools will become enabled if the context and scenario is right.


















Also important to note is that NOT every tool in SeaDAS has an access point within the one of the toolbars.  Some tools are only found in the Menu or via the text-search tool.

So what happens if we want to RESTORE the toolbars arrangement back to the original default factory settings.  At present there is no GUI based way of doing this, but you can do this if you are familiar with basic command line operations.   Simply open a terminal window and delete the following file: ~/.seadas8/config/Toolbars/Standard.xml.  This file stores all the metadata regarding our toolbar setup preferences.  Once we delete the file, then when we reopen SeaDAS, the toolbars will be back to their default settings.

WRAPUP points and SeaDAS vs SNAP

To wrap things up I'd like to point out that if you are a user of the SNAP application, you will notice that the toolbar arrangement, the toolbar names, what tools are contained in each toolbar, and even many of the icons do differ from SeaDAS.  But the toolbar concept is the same, each toolbar icon points to the same respective tool (although in some cases SeaDAS may have a revised or modified version of the SNAP equivalent tool).

 


Now you should have a good grasp on what SeaDAS toolbars are and how you can use them to customize your SeaDAS application.  




Check the description below of this video for links to the SeaDAS web page and any addendum notes to this video.  YouTube comments are disabled on this channel, but you can seek further help on the SeaDAS user community forum.



So what can we do?  I'm gonna show you that we can move these toolbars around, customize them, and even make our own personal customized toolbars.




We can see that if there are too many tools to be displayed then a dropdown menu appears in the toolbar.  


If you drag around a lot of toolbars, it is possible you can experience a quirky screen repaint issue where your toolbars seemly disappear, but don't worry, they are actually still there, just drag around a toolbar and everything will refresh or you can close and reopen SeaDAS and everything will be refreshed.

