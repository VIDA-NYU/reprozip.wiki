On Fridays, please devote at least a half hour to reflect on the work you've done over the previous week. Please use this format:

## Date
What you've done during the week 
* (can be a bulleted list or as detailed as you want).

***

# Week 1 

* Learned more about ReproZip by going through overview video and overall documentation.
* Picked up unpacking examples - digits-sklearn-OpenCV and bus-vis, applied them using the terminal as well as the GUI interface, to better understand GUI requirements.
* Started working with packing for digits-sklearn-OpenCV and bus-vis using demo VMs and got a hands-on on steps involved in packing and what could be added to the packing GUI.
* While testing the demo VM, reported one of the broken demo VM with the name "dev".
* Made a draft of the step by step processes that should be involved in the packing GUI. Broke them down into 3 basic steps - 1. Tracing 2.Editing Configuration files 3.Packing. 
* Researched about the Tkinter and pyQT. Since, although pyQT offers a wide range of widgets and customizations, it is massive and has dependency issues. 
* In the Friday meeting, discussed the draft for Reprozip Packing GUI and noted down the changes to be done. 

***

# Week 2

* Prepared a Mock-up of the GUI with proto.io and discussed the Mock-Up with the team
* Noted added features like - having a browse button so as to specify the executable, showing the size of the RPZ file before and after packing, adding customizations options such as renaming input/output files, adding/removing files.
* Made some more changes to the mock-up, so as to make it most convenient for a user to use Packing GUI without any hassle. 
* Finalised on using Tkinter for the Packing GUI for Reprozip 
* Revised the mock-up and it can be seen at - https://pr.to/SZ441V/
* Went through Tkinter docs and tutorials to get a better  idea
* Started working on the first window for the first step - Trace. 

# Week 3 

 * Added buttons to Browse and Trace with an entry box to specify a name for the Current Run.
 * Linked Browse to enable the user to set the working directory
 * While providing an entry to run a command would work for python scripts when we want to run an application like running a web server setting a default program to run wouldn't work. 
 * Discussed the problem and finalized to have a native Linux terminal.
 * With this, also decided to have an entry to accept arguments for command line arguments from the user, so that it's easy to keep a track.

# Week 4
 * Started working on the second window, to add more runs.
 * Added a list box to display the existing runs and button to add another run.
 * Initially, had a little bug with the variable storing the run name, since we are destroying the previous window, it was destroyed as well. 
 * Finally, finished the add run window.