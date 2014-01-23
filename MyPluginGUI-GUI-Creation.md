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

NOTE: lines 129-135 are very specific to Qt3. The things they implement are done differently in Qt4, so keep that in mind if using RTXI v2.0 or greater. 

###Create GUI for Variables <a name="guisect3"></a>
Back to [top](#pagetop)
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
###Add Layouts and Show Window <a name="guisect4"></a>
Back to [top](#pagetop)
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

