Welcome and thank you for using uPMT !

_Do not hesitate to contact us if anything in this doc needs improvement._

_Please use https://github.com/yprie/uPMT/issues to report bugs and ask for features._ 

## Installing and launching uPMT  

See the [Installation guide](https://github.com/coco35700/uPMT/wiki/Installation-Guide).

## Using uPMT

At launch, you can choose:
* to “Open a selected project” after you selected a project from the list of recent projects;
* to “Open a project from a file” by selecting a file with the .upmt extension;
* or to “Create a new Project”.


### What is a description of an experience?

A description is composed of a hierarchical sequence of "moments" (center panel).
Moments are organized horizontally (meaning that a moment occurs after/before another one), or vertically (meaning that a moment is a sub-moment of its upper moment).
A moment is further described by categories taken from the schema (left pane), in which you can add values to the category's properties . For example, one category could be "Bodily feeling", and have a property called "temperature" which could take "hot" or "cold" as values. Descriptemes (ie. text excerpts) are used to justify both the moments and their properties' values. You can use several descriptemes for the same moment or the same property. 

### How to model an experience described in a transcription?

* first create a new interview by giving some metadata and a .txt file containing a transcription of an interview (make sure the file is UTF8 encoded).

* to create a first moment : drag and drop the moment in the upper pane to the central pane. You can also select an excerpt from the transcription in the right pane, and drag and drop it in the middle pane: a moment will be created with this descripteme.

* to add a moment after or before another : drag and drop the moment in the upper pane at the right (resp. at the left of) of an existing moment.

* to add a sub-moment to another : drag and drop the moment in the upper pane **inside** an existing moment

* to move a moment, grab it by the upper part and drop where indicated. All its sub-moments will be moved accordingly. 

* to name a moment, double click on the text in the upper part, and type the name of the moment. If you type the “space” character a list of all moments’ names will appear, from which you can choose. If you type a few characters the proposed names will contain those.

* to further describe a moment: drag and drop a category from the left pane into it, and give values to its properties if needed. Using the “space” character will trigger a list with all the values for that properties. Typing a few characters will display a reduced list. 

* to delete a category within a moment, simply select it and press Suppr key.

* to add a descripteme (transcription excerpt) to a moment: click on the quotation mark icon on the upper left of the moment, select the excerpt, and validate. The quotation mark is now black, and you can hover on it to see the excerpt(s).  

* to add a descripteme (transcription excerpt) to a property: click on the quotation mark icon on the left of the property, select the excerpt, and validate. The quotation mark is now black, and you can hover on it to see the excerpt(s).

* to change the color of a moment: use the menu (...) on the upper right of the moment.

* to undo/redo any action : type Ctrl+Z/Y if you're working on a Windows platform, and Cmd+Z/Y if it's Mac OS or select one of the options of the "Edit" menu.

* to analyse an element's occurrence frequency: select the "Tools" menu and select one of the stats options.

* to compare moments between different interviews of the same project, select the "Tools" menu and select "Comparison between moments of interviews"

* to save the project: use the keyboard shortcut Ctrl+S ( if Windows) or Cmd+S (if Mac OS). You can also select "Save project" option in the "File" menu. If you need to save a project into another directory, you can select "Save project as" option in the same menu.

### How to create a schema adapted to your description needs?

Add or modify Folders, Categories, and Properties in the left pane.

You can add a color to a category (this will color its name when used to describe a moment).

You can move a category or a folder from one folder to another.

All the interviews (e.g. descriptions) in a project will use the same schema, allowing for comparison between them. 

### How to change the current project?

You can open a recent project, or open an existing project by selecting either the "Open recent project" or the "Open project from file" option in the "File" menu.

*Question?* Send a mail to yannick.prie@univ-nantes.fr and gwenaelle.gouriten@etu.univ-nantes.fr