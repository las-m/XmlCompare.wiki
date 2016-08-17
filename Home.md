# XmlCompare 
We use .ctr files, which are basically Xml files, to define the parameters for a run of our experiment. 
XmlCompare is a program that is able to compare the .ctr files and represent the results graphically. 
XmlCompare uses a MatLab GUI for user interaction and is therefore mostly write in MatLab. 
Under the surface XmlCompare makes use of python modules to parse and pre-process the .ctr files.  
## Context
For our experiment we have several analog and digital channels. These channels are controlled by a special software we use.
The way the software controls the experiment is defined in xml files, we call control files and thus use the ending .ctr.
The digital channels just get turned on/off on certain times during the experiment and thus the channel data during a cycle of the 
experiment can be represented by an array containing ones and zeros. The analog channels are associated with certain numerical
values. These numerical values are determined by formulas that are specified in the .ctr file. These formulas sometimes include
variables. The values of these variables for a cycle are defined in the .ctr file. In addition to the variables used in formulas, there are time variables. 
Time variables are used for the timing of certain processes and events during a cycle.    
## Functionality and design
XmlCompare compares the variables and channeldata of two given .ctr files. The results are presented graphically. Channels
with matching data and variables with matching values that appear in both .ctr files are not displayed at all in the GUI. 
The GUI consist of the following elements.
###Divergent variables table
If a variable exists in both xml files, but the value diverges, the variable and the values are displayed in an uitable containing all such variables. 
###Divergent channel box
If a channel exists in both xml files, but the channel data diverges at some point of the cycle the channel name is displayed in a listbox that contains the names of all such channels.
Due to restrictions for MatLabs variable names some channels are renamed. If a channel starts with a number the python modules put 'renamed_' before the actual
name of the channel. If a channel name contains an empty space or a special character MatLab cannot deal with it is substituted. If a channel is digital, I append '_Digital' to its end. 
###Plot Window
When a name is clicked on in the listbox that contains the diverging channels three plots are created. For each .ctr there is a plot which represent the channels signal (y-axis), which is plotted against the time (x-axis, in ms). 
Whenever a digital channel is turned off the signal has the value 0 and if the channel is turned on the signal has the value 1. 
For analog channels the actual signals, defined by the formulas, are plotted. The third Plot takes a value, defined by the user, if the channel data diverges and is zero if the data matches. 
The solid line represents the data of the file called Xml1 in the program, the dotted line the data of what is called xml2 and the dashed line is the plot that indicates that the data diverges.
###Legend
A Legend is created automatically in the upper right corner, when a plot is created.
###Delete all plots button
A click on the delete-all-plots-button does what the name suggests: It deletes all plots and resets the Legend. 
###Not comparable variables button
Opens a new window that contains two listboxes. Each listbox contains the variables that only appear in the associated xml.
###Not comparable channels button           
Opens a new window that contains two listboxes. Each listbox contains the channels that only appear in the associated xml.
###Choose xml1 button
A click on the Choose-xml1-button opens an uigetfile window that allows the selection of a file ending with .xml or .ctr. On the left side of the button is the path to the 
currently selected xml file displayed in a text box. Left to the path is a textbox that contains 'XML1' which is the name used consistently in the program for the xml file corresponding to the path next to the Choose xml1 button.  
###Choose xml2 button
A click on the Choose-xml2-button opens an uigetfile window that allows the selection of a file ending with .xml or .ctr. On the left side of the button is the path to the 
currently selected xml file displayed in a text box. Left to the path is a textbox that contains 'XML2' which is the name used consistently in the program for the xml file corresponding to the path next to the Choose xml2 button
###Menu     
At the top of the GUI is a menu bar with two items: Settings and info. When the settings item is clicked a dropdown menu opens which contains currently only one item: channel settings. 
####Channel settings
The channel settings open in a new
window. The window is filled by a table with 6 columns, containing channel names (Only comparable, diverging channels), selection state (determines if the channel is displayed in the divergent channels listbox) 
and colour, offset and scale for the channel data plots as well as a column (In the program refered to as as Diff Value) that contains the value of the third plot,
if the channel data diverges. The rows are filled automatically with the divergent channels. The defaults are 1 for selection state, 0 for offset, 1 for scale and 1 for Diff value. The colour defaults vary, but since I only have 7 colours the colour default repeats every 8th channel. Every table item, except the channel name, can be changed by the user. In addition the window contains an editbox and a find-button
that can be used to find a certain channel. The user must copy (e.g. from the divergent channel listbox) or type a channel name into the edit box and click the find button. If the channel can not be found the focus is 
on the empty edit box to retry. When the user is ready he/she clicks the apply button and the settings are applied to the plots and the divergent channel listbox. 
####Info
When the info item is clicked a new window appears with some basic information about the program.        
##Installation
If you do not have a compiled version of the program you need the MatLab software. I developed the program with MatLab 2015b but I do not see why it should not be downward compatible. The python.m file assumes your python directory 
is C:\Python32 (default). Like the directory suggests I developed the program, using [python 3.2](https://www.python.org/downloads/release/python-326/). In addition you need to install [scipy](https://www.scipy.org/) and [numpy](http://www.numpy.org/). 
After downloading the files you need to create a folder named Pythonscripts in your MatLab working directory and put all the .py files in there (Or you just change this in the
MatLab code). Make sure you are privileged to create new folders in your MatLab working directory, because a folder named temp will be created, which is used by the program to store some .mat files. Now open the
MainFormNew.m file and run it. After you chose two .ctr files the GUI should show an evaluation of them.   