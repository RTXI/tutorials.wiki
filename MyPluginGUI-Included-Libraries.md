[[Back|https://github.com/RTXI/tutorials/wiki/MyPluginGUI-Base-Code#wiki-ssect1]]
####Included Libraries
<a name="pagetop"></a>Jump to explanations for lines [6](#cexplain6), [7](#cexplain7), [8](#cexplain8), [9](#cexplain9), [10](#cexplain10), [11](#cexplain11), [12](#cexplain12), [13](#cexplain13), [14](#cexplain14), [15](#cexplain15), [16](#cexplain16), [17](#cexplain17), [18](#cexplain18)

````
  1 /*  
  2  * This is a template implementation file for a user module derived from  
  3  * DefaultGUIModel with a custom GUI.  
  4  */  
  5   
  6 #include <my_plugin_gui.h>  
  7 #include <main_window.h>  
  8 #include <qgridview.h>  
  9 #include <qhbox.h>  
 10 #include <qhbuttongroup.h>  
 11 #include <qlabel.h>  
 12 #include <qlayout.h>  
 13 #include <qpushbutton.h>  
 14 #include <qtimer.h>  
 15 #include <qtooltip.h>  
 16 #include <qvalidator.h>  
 17 #include <qvbox.h>  
 18 #include <qwhatsthis.h>  
```` 


<a name="cexplain6"></a>[6](#pagetop) Include the header file described previously. 

<a name="cexplain7"></a>[7](#pagetop) \<main_window.h\> 

<a name="cexplain8"></a>[8](#pagetop) \<qgridview.h\> is used to orient objects in a grid structure. The functions in this package essentially allow users to define a grid to use to orient different widgets. 

<a name="cexplain9"></a>[9](#pagetop) \<qhbox.h\> is a class that creates QHBox objects that orgainize child widgets in a horizontal row.

<a name="cexplain10"></a>[10](#pagetop) \<qhbuttongroup.h\> works similarly to <qhbox.h> except that it is intended to contain buttons, which are themselves definined in another Qt package.

<a name="cexplain11"></a>[11](#pagetop) \<qlabel.h\> contains functions that enable users to embed text into a GUI. 

<a name="cexplain12"></a>[12](#pagetop) \<qlayout.h\> has functions that allows customization of where buttons, windows, etc. are located

<a name="cexplain13"></a>[13](#pagetop) \<qpushbutton.h\> is a class that creates buttons in the GUI that are animated to be depressed/pushed down when clicked. 

<a name="cexplain14"></a>[14](#pagetop) \<qtimer.h\> contains functions that can be used for benchmarking purposes. It's used within default_gui_model to time screen refreshing.

<a name="cexplain15"></a>[15](#pagetop) \<qtooltip.h\> allows users to add tooltips to QObjects and their derivatives. (Tooltips are messages that are displayed when a mouse hovers over something. In many GUIs, for example, hovering the mouse over something like 'Open' or 'Save' will cause a small message to appear explaining what the option over which the mouse hovers does. Those messages are tooltips.)

<a name="cexplain16"></a>[16](#pagetop) \<qvalidator.h\> checks for values entered into widgets to ensure they match the underlying specifications.

<a name="cexplain17"></a>[17](#pagetop) \<qvbox.h\> operates identically to <qhbox> except that this class orients child widgets in a vertical column. 

<a name="cexplain18"></a>[18](#pagetop) \<qwhatsthis.h\> provides help text and informations to users about different widgets when the code is run.