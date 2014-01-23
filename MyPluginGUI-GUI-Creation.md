[[Back|https://github.com/RTXI/tutorials/wiki/MyPluginGUI-Base-Code#wiki-ssect4]]
###GUI Creation <a name="pagetop"></a> 
createGUI is the most involved function provided in MyPluginGUI, and as such, this explanation is split into several subsections. 

**NOTE:** &nbsp;create_GUI is VERY representative of Qt3 and NOT Qt4 and higher. Boxes and windows are implemented differently in Qt4. 
###Table of Contents
1. [Setting Initial Layouts](#guisect1) (80-100)
2. [Create Button Groups] (#guisect2) (100-126)
3. [Create GUI for Variables] (#guisect3) (127-200)
4. [Add Layouts and Show Window] (#guisect4) (201-211)

###Setting Initial Layouts <a name="guisect1"></a>
Back to [top](#pagetop)

<a name="blocktop1"></a> Jump to explanations of lines [87](#cexplain87), [90](#cexplain90), [94](#cexplain94), and [98-99](#cexplain98). 
````
 80 /*  
 81  * The following code is an example of how to overload the createGUI()  
 82  * function to generate a custom GUI. Sections of this code are copied  
 83  * from DefaultGUIModel.  
 84  */  
 85   
 86 void  
 87 MyPluginGUI::createGUI(DefaultGUIModel::variable_t *var, int size)  
 88 {  
 89   
 90   setMinimumSize(200, 300); // Qt API for setting window size  
 91   
 92   //overall GUI layout with a "horizontal box" copied from DefaultGUIModel  
 93   
 94   QBoxLayout *layout = new QHBoxLayout(this);  
 95   
 96   //additional GUI layouts with "vertical" layouts that will later  
 97   // be added to the overall "layout" above  
 98   QBoxLayout *leftlayout = new QVBoxLayout();  
 99   //QBoxLayout *rightlayout = new QVBoxLayout();  
````
<a name="cexplain87"></a>[87](#blocktop1): This is the script that generates the actual GUI display. It is an overloaded instance of the createGUI function from DefaultGUIModel, meaning that the compiler ignores the way the createGUI function is implemented in the parent class DefaultGUIModel in lieu of the definition here in MyPluginGUI.  
<br></br>

<a name="cexplain90"></a>[90](#blocktop1): setMinimumSize sets the minimum size in pixels for the window. This prevents the user from resizing the window to anything smaller than 200x300.  
<br></br>

<a name="cexplain94"></a>[94](#blocktop1): "layout" is a pointer of type QBoxLayout, and it points to a QHBoxLayout object. Because QHBoxLayout inherits from QBoxLayout, there is no error. Pointers in C++ can be of the base class and still point to derived classes. QHBoxLayout indicates the layout of things to be added to the window: a horizontally-oriented group. The "new" part of the line tells the compiler to allocate memory for the object, and the constructor only requires the pointer for the parent object. The module itself is the parent widget, so the keyword "this" is used. 

The effect of this line is for the main window for MyPluginGUI to be subdivided into horizonal windows. Qt has been left to handle sizing and spacing under the hood. The following lines will add content to the horizontally-oriented subwindows. This will all be detailed as they occur in the code.  
<br></br>

<a name="cexplain98"></a>[98](#blocktop1): The base code is implemented so that leftlayout denotes the left side of "layout", the QHBoxLayout defined earlier. leftlayout is a pointer to a QVBoxLayout object, which basically orients inserted objects vertically. Another possible QVBoxLayout pointer one could define is rightlayout. It is not implemented or included here, so any definition of it is left to the user. The idea is for MyPluginGUI is to enable users to add whatever they want to the right part of the main window set by the pointer "layout" and display it as they see fit. In the lines below, we will create a few objects that will all be added to leftlayout.

Note that "rightlayout" does not have to be named "rightlayout". It is simply called that here for conceptual symmetry. If s/he wants, a user can add several windows to the right of "leftlayout". 

Also note that the only reason "leftlayout" is placed on the left is because it is added to "layout" first. Anything added to a layout is oriented in the order in which they are added. A horizontal layout adds things from left to right, and a vertical one orients things top to bottom. 

### Create Button Groups <a name="guisect2"></a>
Back to [top](#pagetop)  

<a name="blocktop2"></a> Jump to explanations for lines [102](#cexplain102), [105-106](#cexplain105), [111-112](#cexplain111), [115](#cexplain115), [116](#cexplain116), [119](#cexplain119), [121](#cexplain121), [125](#cexplain125)
````
101   // this is a "horizontal button group"  
102   QHButtonGroup *bttnGroup = new QHButtonGroup("Button Panel:", this);  
103   
104   // we add two pushbuttons to the button group  
105   QPushButton *aBttn = new QPushButton("Button A", bttnGroup);  
106   QPushButton *bBttn = new QPushButton("Button B", bttnGroup);  
107   
108   // clicked() is a Qt signal that is given to pushbuttons. The connect()  
109   // function links the clicked() event to a function that is defined  
110   // as a "private slot:" in the header.  
111   QObject::connect(aBttn, SIGNAL(clicked()), this, SLOT(aBttn_event()));  
112   QObject::connect(bBttn, SIGNAL(clicked()), this, SLOT(bBttn_event()));  
113   
114   //these 3 utility buttons are copied from DefaultGUIModel  
115   QHBox *utilityBox = new QHBox(this);  
116   pauseButton = new QPushButton("Pause", utilityBox);  
117   pauseButton->setToggleButton(true);  
118   QObject::connect(pauseButton, SIGNAL(toggled(bool)), this, SLOT(pause(bool)));  
119   QPushButton *modifyButton = new QPushButton("Modify", utilityBox);  
120   QObject::connect(modifyButton, SIGNAL(clicked(void)), this, SLOT(modify(void)));  
121   QPushButton *unloadButton = new QPushButton("Unload", utilityBox);  
122   QObject::connect(unloadButton, SIGNAL(clicked(void)), this, SLOT(exit(void)));  
123   
124   // add custom button group at the top of the layout  
125   leftlayout->addWidget(bttnGroup);  
````
<a name="cexplain102"></a>[102](#blocktop2). A QHButtonGroup pointer called "bttnGroup" points to an object that will contain some buttons for one of the windows. As one may guess, it is a layout object that places buttons in a horizontal row. The QHButtonGroup contructor requires the name of the object and the parent widget.  
<br></br>

<a name="cexplain105"></a>[105-106](#blocktop2): This bit adds two buttons to the QHButtonGroup pointed to by "bttnGroup". These buttons are referenced by the pointers "aBttn" and "bBttn", and they are instances of QPushButton. QPushButton is a Qt-defined class that displays a button that is animated to get pushed down when a user clicks it.  
<br></br>

<a name="cexplain111"></a>[111-112](#blocktop2): connect() is a function used to implement Qt's signals and slots mechanism. It is basically how Qt objects talk to one another. They can emit a SIGNAL(), which can be references to numerical values, states of GUI buttons, clicks of menubar options, etc., that are triggered by an event and sent to another object's SLOT(), which allows the object to act on the signal sent by another. For example, suppose there is a QMenuBar object that has an option "Close". One can connect the signal sent when a use clicks on the "Close" option to the exec() or quit() function of the parent object, closing the entire window and all its components. 

"SIGNAL" and "SLOT" are Qt-defined macros, as are the "Q_OBJECT", "signals", and "slots" words defined in the header file. A macro in generic C/C++ cases are identifiers that tell the preprocessor to replace the identifier with actual C++ code. The macros used in Qt are similar in that they represent identifiers that are replaced with actual code for the compiler to process, but they differ in that the replacement is not handled by the preprocessor. Rather, these macros are replaced by Qt's meta-object compiler, aka moc. The exact definitions of each macro can be found in the Qt source code in qtobjectdefs. Not much more detail will be provided here, but if curious, [this site](www.woboq.com/blog/how-qt-signals-slots-work.html) has a thorough explanation of the process. Keep in mind that it refers to Qt5, but the meta-object compiler information is still applicable. 


Here, connect is used to connect the signal sent when a QPushButton is clicked to the function "aBttn_event", which is a member function of the MyPluginGUI class. The syntax for the connect function is as follows:

QObject::connect(Pointer to object emitting signal, SIGNAL(the signal), pointer to receiving object, SLOT(response to signal))

It should be noted that the arguments to SIGNAL and SLOT here are member functions of the objects to which their respective pointers point.  
<br></br>

<a name="cexplain115"></a>[115](#blocktop2): This the creation of a QHBox called "utilityBox" that will contain buttons that allow users to pause and close the module and tell it when a parameter is to be modified.  
<br></br>

<a name="cexplain116"></a>[116](#blocktop2): This QPushButton will be part of utilityBox. It is set to True when the module is loaded so that the module will start out paused, and it's connected to the pause() function that implements pausing for the module. This button can be toggled on or off, so toggled(bool) is used instead of clicked(). If clicked() were used, the module would only pause for however long it took to process the instant the button was clicked, and then the module would resume.  
<br></br>

<a name="cexplain119"></a>[119](#blocktop2): "Modify" is another button that allows the user to tell MyPluginGUI that a value has been changed. Whenever a user changes a parameter by typing it in, the change, though displayed in the GUI, will not be recorded in the program itself until the "Modify" button is pressed. The button returns a clicked() signal and connects it to the modify() function.  
<br></br>

<a name="cexplain121"></a>[121](#blocktop2): "Unload" closes the module and removes it from the RTXI workspace. Hence, clicking it triggers the exit() function.  
<br></br>

<a name="cexplain125"></a>[125](#blocktop2): "leftlayout", the child of "layout" which was defined earlier, is added to "bttnGroup". This is done through the addWidget function, which is a member of the QBoxLayout class, which adds a QWidget, the base class for QPushButton, to a QLayout.  

###Create GUI for Variables <a name="guisect3"></a>
Back to [top](#pagetop)

**NOTE:** lines 129-135 are very specific to Qt3. The things they implement are done differently in Qt4, so keep that in mind if using RTXI v2.0 or greater.

<a name="blocktop3"></a> Jump to explanations for lines [129](#cexplain129), [131](#cexplain131), [133](#cexplain133), [134](#cexplain134), [135](#cexplain135), [137](#cexplain137), [138](#cexplain138),[140](#cexplain140), [142](#cexplain142), [144](#cexplain144), [145](#cexplain145), [146](#cexplain146), [147](#cexplain147), [149-50](#cexplain149), [152](#cexplain152), [154](#cexplain154), [156](#cexplain156), [157](#cexplain157), [159](#cexplain159), [166-69](#cexplain166), [172](#cexplain172), [173-74](#cexplain173), [176-81](#cexplain176), [183-87](#cexplain183), [189-92](#cexplain189), and [195](#cexplain195)
````
127   // copied from DefaultGUIModel DO NOT EDIT  
128   // this generates the text boxes and labels  
129   QScrollView *sv = new QScrollView(this);  
130   sv->setResizePolicy(QScrollView::AutoOneFit);  
131   leftlayout->addWidget(sv);  
132   
133   QWidget *viewport = new QWidget(sv->viewport());  
134   sv->addChild(viewport);  
135   QGridLayout *scrollLayout = new QGridLayout(viewport, 1, 2);  
136   
137   size_t nstate = 0, nparam = 0, nevent = 0, ncomment = 0;  
138   for (size_t i = 0; i < num_vars; i++)  
139     {  
140       if (vars[i].flags & (PARAMETER | STATE | EVENT | COMMENT))  
141         {  
142           param_t param;  
143   
144           param.label = new QLabel(vars[i].name, viewport);  
145           scrollLayout->addWidget(param.label, parameter.size(), 0);  
146           param.edit = new DefaultGUILineEdit(viewport);  
147           scrollLayout->addWidget(param.edit, parameter.size(), 1);  
148   
149           QToolTip::add(param.label, vars[i].description);  
150           QToolTip::add(param.edit, vars[i].description);  
151   
152           if (vars[i].flags & PARAMETER)  
153             {  
154               if (vars[i].flags & DOUBLE)  
155                 {  
156                   param.edit->setValidator(new QDoubleValidator(param.edit));  
157                   param.type = PARAMETER | DOUBLE;  
158                 }  
159               else if (vars[i].flags & UINTEGER)  
160                 {  
161                   QIntValidator *validator = new QIntValidator(param.edit);  
162                   param.edit->setValidator(validator);  
163                   validator->setBottom(0);  
164                   param.type = PARAMETER | UINTEGER;  
165                 }  
166               else if (vars[i].flags & INTEGER)  
167                 {  
168                   param.edit->setValidator(new QIntValidator(param.edit));  
169                   param.type = PARAMETER | INTEGER;  
170                 }  
171               else  
172                 param.type = PARAMETER;  
173               param.index = nparam++;  
174               param.str_value = new QString;  
175             }  
176           else if (vars[i].flags & STATE)  
177             {  
178               param.edit->setReadOnly(true);  
179               param.edit->setPaletteForegroundColor(Qt::darkGray);  
180               param.type = STATE;  
181               param.index = nstate++;  
182             }  
183           else if (vars[i].flags & EVENT)  
184             {  
185               param.edit->setReadOnly(true);  
186               param.type = EVENT;  
187               param.index = nevent++;  
188             }  
189           else if (vars[i].flags & COMMENT)  
190             {  
191               param.type = COMMENT;  
192               param.index = ncomment++;  
193             }  
194   
195           parameter[vars[i].name] = param;  
196         }  
197     }  
198   
199   // end DO NOT EDIT  
````

<a name="cexplain129"></a>[129](#blocktop3): "sv" is a pointer to a QScrollView object. QScrollView is a class that creates a scrollable area. What this means is that when the elements within the window exceed the size of the window, horizontal and/or vertical scrollbars appear that enable users to view all the content without resizing the elements contained in the window. 

QScrollView has four children, the scollable window (i.e. the viewport), the horizontal scrollbar, the vertical scrollbar, and the central widget, which is a small element that connects the horizontal and vertical scrollbars at the corner where they meet. 

Once defined, the dimensions for "sv" and its resizing policies can be set. The setResizePolicy() function specifies how the widget can resize itself. The option provided here, "AutoOneFit", makes the window fit any widget within as long as there is only one. If there are more, the options are not specified, and QScrollView reverts to default behavior. 

Once the QScrollView is set, objects can be added to it, and it can be added to other objects, too.  
<br></br>

<a name="cexplain131"></a>[131](#blocktop3): Here, "sv" is added to "leftlayout". Recall that "leftlayout" is a pointer to a QVBoxLayout, so the "sv" will be displayed below "utilityBox".  
<br></br>

<a name="cexplain133"></a>[133](#blocktop3): The window that contains the scrollable content in "sv" is its viewport. It can be called by the viewport() function, which returns the address of the viewport object. Here it is called and its return value stored in a QWidget object deigned to be named "viewport", for clarity.  
<br></br>

<a name="cexplain134"></a>[134](#blocktop3): In order for changes to "viewport"'s members to be reflected in "sv", the addChild function is called. addChild() is the function that adds things to a widget. It is similar to addLayout, but it only takes widgets as arguments. addLayout only take layouts.  
<br></br>

<a name="cexplain135"></a>[135](#blocktop3): QGridLayout is another type of QLayout. Unlike the two encountered previously, QVBoxLayout and QHBoxLayout, QGridLayout creates a grid with areas where widgets can be inserted. Each area is denoted by a set of coordinates, and it is possible for windows to occupy more than one area, making this layout an effective means of controlling and customizing displays.  

QGridLayout's constructor takes the pointer to the parent widget, which in the case of "scrollLayout" is the pointer called "viewport". The second argument is the intial number of rows. The third is the initial number of columns. More rows and columns will be added to "scrollLayout" as they are appended to QGridLayout via the addWidget function.  
<br></br>

<a name="cexplain137"></a>[137](#blocktop3): The following parameters are counters for different data types contained in the vars array.
  1. nstate = number of STATE variables
  2. nparam = number of PARAMETER
  3. nevent = number of EVENT
  4. ncomment = number of COMMENT

As each data type is not native to C++, the variables are declared as type size_t. size_t is a generic type that denotes the size of any object.  
<br></br>

<a name="cexplain138"></a>[138](#blocktop3): This for loop iterates over all the elements of the vars array and creates GUI objects to be stored in scrollLayout.  
<br></br>

<a name="cexplain140"></a>[140](#blocktop3): This if statement checks the elements of vars to see if certain criteria are met. If so, then the script enclosed in the curly brackets following the if statement will be executed. If not, then it is ignored. The first check The if statement also checks the elements of vars to see if they are types PARAMETER, STATE, EVENT, or COMMENT. Note that there is no search for types INPUT or OUTPUT. This means that any incoming or outgoing signals with other objects within RTXI connected to MyPluginGUI will not be displayed in the GUI itself.  
<br></br>

<a name="cexplain142"></a>[142](#blocktop3): param is an object of type param_t. param_t is a struct that contains five elements:
  1. QLabel * label - the text string that appears as the name of the object in the GUI
  2. DefaultGUILineEdit * edit - the text window object where users enter changes to parameters
  3. IO::flags_t type - indicator for the data type of a variable, such as PARAMETER or STATE
  4. size_t index - counter used to index the object based on how many of the same type have been counted
  5. QString * str_value - stores the value of the object as a QString

param_t is used for defining elements to be loaded into the GUI. Each element appears as a QLabel next to a DefaultGUILineEdit object. An explanation for the geometry is provided below.

When the GUI is running, users are able to enter values into the DefaultGUILine edit window and change them. When such a change occurs, the new value is checked to see if it's a valid input. If so, it is then converted to a QString and stored in str_value.  
<br></br>

<a name="cexplain144"></a>[144](#blocktop3): This line assigns a QLabel to the label variable within param. The "." operator in "param.label" causes assignment to the "label" member of the param_t struct. The QLabel constructor takes as input either a QString or standard string followed by the pointer of the parent widget. As the window is being added to the viewable area of sv, the parent object is the QWidget "viewport". Regarding the first parameter, the string, remember that vars is an array of variable_t structs. Each struct has two strings and a flag as members. The name of a particular variable_t object is stored in name, so to get the name of all objects in vars, one uses vars[i].name, where i is the iterator that iterates from 0 to the length of the vars array.  
<br></br>

<a name="cexplain145"></a>[145](#blocktop3): The newly defined QLabel is now added to scrollLayout. The grid coordinate system for QGridLayout sets (0,0) as the top left corner, and the first number in the pair is the row and the second the column. Because labels are here intended to be on the left, param.label is placed at (0,0). The row coordinate is determined by parameter.size(). "parameter" is a vector defined in workspace.cpp that stores parameter_t structs, and vectors are C++ are arrays with changeable size. As the loop iterates, all the vars elements that pass the if check on line 140 will be stored in "parameter". Coordinates are set using the vector's size() member function. 

Note that with the base code alone, the iterator itself could be used to set the coordinates for the widgets. Be aware, though, that if there were any variable_t structs whose flags member was INPUT or OUTPUT, they would not be added to the GUI because of the if statement on line 140. That means that if INPUTs or OUTPUTs were present, the iterator cannot be used, as the length of the vars array will not match the number of variable_t elements that pass the if check on 140.  
<br></br>

<a name="cexplain146"></a>[146](#blocktop3): This line operates more or less the same as line 144. The difference is that the "edit" member of param is being filled with a DefaultGUILineEdit object.  
<br></br>

<a name="cexplain147"></a>[147](#blocktop3): The DefaultLineEdit object created in 146 is added to the grid. It's in the same row, but in the second column.  
<br></br>

<a name="cexplain149"></a>[149-150](#blocktop3): The tooltip description of each QLabel set to be the tooltip string in the "description" member of a variable_t struct. The add function that is called takes first the object to which the tooltip is to be applied and then the tooltip description string itself as arguments. The same tooltip is provided for the QLabel and the DefaultGUILineEdit objects.  
<br></br>

<a name="cexplain152"></a>[152](#blocktop3): This series of if statements is used to determine the type of variable being displayed and to execute the appropriate behavior. The first checks whether the "flags" member of an element of vars matches PARAMETER.  

The PARAMETER, STATE, EVENT, etc. types are not actual data types but are hex numbers set in io.h, default_gui_model.h, and workspace.h. That is why the bitwise AND operator (&) is used and not something else, such as "==". The if statement checks whether the objects flag, which is a hex number, matches PARAMETER, another hex number, using a bitwise AND. Each possible label is a hex number with a single non-zero bit. The position of the non-zero bit corresponds to a given type. For example, 0x1 == INPUT and 0x2 == OUTPUT. For inputs of type PARAMETER, the addition of a type uses a bitwise OR that adds an additional non-zero bit that is unique to a given type, such as DOUBLE. The utility of this is demonstrated in line 154.  
<br></br>

<a name="cexplain154"></a>[154](#blocktop3): If the object is of type PARAMETER, then this line and the following if statements are executed. The "flags" variable, which line 152 determined to be of type PARAMETER, is checked to see if it is a DOUBLE using a bitwise AND. As AND is a unique hex number, the returned value is non-zero only if the same bit is non-zero in flags. Recall that DOUBLE is set with a bitwise OR. If a nonzero value is returned, then the if block executes. If not, it is ignored.  
<br></br>

<a name="cexplain156"></a>[156](#blocktop3): param.edit is of type DefaultGUILineEdit, and the setValidator function is used to check whether any user input into the line editor is valid. Here, any double is a valid input, so a new QDoubleValidator object is attached to param.edit.  
<br></br>

<a name="cexplain157"></a>[157](#blocktop3): An addition step is added here to set the data type. It could be accomplished elsewhere, and it could also have been copied from vars[i].flags.  
<br></br>

<a name="cexplain159"></a>[159-164](#blocktop3): Performs the same checking method for an UINTEGER, which is meant to stand for unsigned integer. The minimum value for an unsigned integer is 0, and this is mimicked in Qt by using QIntValidator to ensure incoming values are integers, and then using setBottom(0) to set the minimum valid integer value to 0. 
<br></br>

<a name="cexplain166"></a>[166-169](#blocktop3): This check is for signed integers, so setBottom isn't needed.  
<br></br>

<a name="cexplain172"></a>[172](#blocktop3): If no data type is specified, then the parameter type defaults to just PARAMETER. This means that users can input anything in that variable's line editor. Strings, integers, floating point numbers, etc. are all accepted, and none are validated.  
<br></br>

<a name="cexplain173"></a>[173-174](#blocktop3): The parameter index is incremented up by 1, and the "str_value" member is set as an undefined QString.  
<br></br>

<a name="cexplain176"></a>[176-181](#blocktop3): This block checks whether a variable is a STATE. STATE variables are fixed at initiation so that users cannot change them when the module is running. The intitial value appears in a DefaultGUILineEdit box. setReadOnly(true) ensures that the value within the box, which is the value of the state, cannot be changed, and setPalleteForegroundColor(Qt::darkGrey) sets the color of the textbox to darker shade than the rest of the box.  
<br></br>

<a name="cexplain183"></a>**??????????**[183-187](#blocktop3): DefaultGUIModel's EVENT types are also read-only. They differ from STATEs in that changes to them are implemented once. After the first change, they are set like STATES.  
<br></br>

<a name="cexplain189"></a>[189-192](#blocktop3): This final block checks whether the parameter is a comment. COMMENTs are, as of 1/15/14, unimplemented. They are intended to be notepads that appear when the module is run so that users can write notes that they can save to read and edit in different sessions.  
<br></br> 

<a name="cexplain195"></a>**?????????**[195](#blocktop3): Once the if statements are executed, the param created at the beginning of the loop on line 142 is added to the parameter array.  
<br></br>


###Add Layouts and Show Window <a name="guisect4"></a>
Back to [top](#pagetop)

<a name="blocktop4"></a> Jump to explanations for lines [202](#cexplain202), [207](#cexplain107), [210](#cexplain210), [214-17](#cexplain214), and [219-21](#cexplain219). 
````
201   // add the 3 utility buttons to the bottom of the layout  
202   leftlayout->addWidget(utilityBox);  
203   
204   // layouts can contain other layouts. if you added components to  
205   // "rightlayout" and added "rightlayout" to "layout," you would  
206   // have left and right panels in your custom GUI.  
207   layout->addLayout(leftlayout);  
208   //layout->addLayout(rightlayout);  
209   
210   show(); // this line is required to render the GUI  
211 }  
````

<a name="cexplain202"></a>[202](#blocktop4): This line adds the utilityBox widget, which contains the "Pause", "Modify", and "Unload" QPushButton widgets, to leftlayout. Recall that leftlayout is a QVBoxLayout, and utilityBox is the third thing that has been added to it, so the box containing the "Pause", "Modify", and "Unload" will be added to the bottom of the MyPluginGUI GUI. 

<a name="cexplain207"></a>[207](#blocktop4): Now, we add leftlayout to layout, the initial QHBoxLayout that represents the layout of the entire module. 

<a name="cexplain210"></a>[210](#blocktop4): By default, in Qt, any windows that are created are hidden unless the function show() is used. 

<a name="cexplain214"></a>[214-217](#blocktop4): This function, called aBttn_event, is left blank so that users can define it with whatever process is necessary. The function is called whenever aBttn, which is displayed in the GUI as a clickable button called "Button A", is clicked. 

<a name="cexplain219"></a>[219-221](#blocktop4): Same as aBttn_event, only that it is triggered when "Button B" is clicked.

