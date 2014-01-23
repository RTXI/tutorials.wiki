Back to [[Home]]
##Introduction <a name="intro"></a>
MyPluginGUI is starter code that enables users to quickly create GUI applications to run when using RTXI. It is designed for user customization of events that are triggered by two built-in buttons. In the base, unaltered code, the built-in buttons have no function. Rather, function is assigned by the user. See the [[Add a Button]] tutorial for details. 

This tutorial is a line-by-line, detailed explanation of MyPluginGUI. The reader is assumed to have at least a limited background in programming to easily understand the entirety of this document. If you find explanations to be convoluted or in other ways inadequate, please email us at <info@rtxi.org>.

###Table of Contents
1. [Introduction](#intro)  
2. [Header File](#header)  
3. [Source File](#source)  
 1. [Included Libraries](#ssect1) (1-19)  
 2. [Members](#ssect2) (20-47)  
 3. [RTXI Functions](#ssect3) (48-79)  
 4. [GUI Creation](#ssect4) (80-212)  
 5. [Button Functions](#ssect5) (213-222)  
4. [Summary](#summary)  


###Header File <a name="header"></a>
Back to [top](#intro)

<a name="hblocktop"></a>See explanations for lines [6](#hexplain6), [8](#hexplain8), [11](#hexplain11), [31-33](#hexplain31), [35](#hexplain35), and [40-43](#hexplain40). 
````
 1 /*  
 2  * This is a template header file for a user modules derived from  
 3  * DefaultGUIModel with a custom GUI.  
 4  */  
 5   
 6 #include <default_gui_model.h>  
 7   
 8 class MyPluginGUI : public DefaultGUIModel  
 9 {  
10   
11   Q_OBJECT  
12   
13 public:  
14   
15   MyPluginGUI(void);  
16   virtual  
17   ~MyPluginGUI(void);  
18   
19   void  
20   execute(void);  
21   void  
22   createGUI(DefaultGUIModel::variable_t *, int);  
23   
24 protected:  
25   
26   virtual void  
27   update(DefaultGUIModel::update_flags_t);  
28   
29 private:  
30   
31   double some_parameter;  
32   double some_state;  
33   double period;  
34   
35 private slots:  
36 // these are custom functions that can also be connected  
37 // to events through the Qt API. they must be implemented  
38 // in my_plugin_gui.cpp  
39   
40   void  
41   aBttn_event(void);  
42   void  
43   bBttn_event(void);  
44   
45 };  
````

<a name="hexplain6"></a>[6](#hblocktop): MyPluginGUI inherits from DefaultGUIModel, adding functions and overriding a few others. DefaultGUIModel is on its own a mechanism by which users can create their own plugins. MyPluginGUI simply obscures some of the more arcane functions and provides a more simplified programming experience. 

<a name="hexplain8"></a>[8](#hblocktop): This is the beginning of the MyPluginGUI class definition.

<a name="hexplain11"></a>[11](#hblocktop): `Q_OBJECT` is a Qt-specific macro used to insert code that implements the signals and slots methods used for communication between different QObjects. QObjects are a basic class from which other Qt classes are derived. Basically, the `Q_OBJECT` macro indicates that the class is to be treated as a QObject. 

<a name="hexplain31"></a>[31-33](#hblocktop): Theses variables are not implemented in the code, but are there for users to use should they need to have a variable to store some parameter or state. `double period;` refers to the rate of data acquisition, so it would be used if some user-made function utilized that information. 

<a name="hexplain35"></a>[35](#hblocktop): "private slots:" is different from "private:". It is a Qt-specific definition for accessibility that applies solely to functions, variables, etc. that are to be connected to objects, events, etc. through the Qt API. 

<a name="hexplain40"></a>[40-43](#hblocktop): For MyPluginGUI, there are two default functions. In the source file, they are connected to buttons so that when a user pushes a button in the GUI, one of the functions here is called. Any additional functions a user makes would have to be declared here for it to be implemented properly through the Qt API. 

###Source File <a name="source"></a>
Back to [top](#intro)  
  
Below is the code from the source file, my_plugin_gui.cpp. It is split into several sections. For code explanations for, click on the header for the corresponding subsection. 

####[[Included Libraries|MyPluginGUI Included Libraries]] <a name="ssect1"></a>
Back to [top](#intro)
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
####[[Members|MyPluginGUI Members]] <a name="ssect2"></a>
Back to [top](#intro)
````
 20 extern "C" Plugin::Object *  
 21 createRTXIPlugin(void)  
 22 {  
 23   return new MyPluginGUI();  
 24 }  
 25   
 26 static DefaultGUIModel::variable_t vars[] =  
 27   {  
 28     { "GUI label", "Tooltip description", DefaultGUIModel::PARAMETER  
 29         | DefaultGUIModel::DOUBLE, },  
 30     { "A State", "Tooltip description", DefaultGUIModel::STATE, }, };  
 31   
 32 static size_t num_vars = sizeof(vars) / sizeof(DefaultGUIModel::variable_t);  
 33   
 34 MyPluginGUI::MyPluginGUI(void) :  
 35   DefaultGUIModel("MyPluginGUI with Custom GUI", ::vars, ::num_vars)  
 36 {  
 37   
 38   QWhatsThis::add(this, "<p><b>MyPluginGUI:</b><br>QWhatsThis description.</p>");  
 39   createGUI(vars, num_vars); // this is required to create the GUI  
 40   update( INIT); // this is optional, you may place initialization code directly into the constructor  
 41   refresh(); // this is required to update the GUI with parameter and state values  
 42 }  
 43   
 44 MyPluginGUI::~MyPluginGUI(void)  
 45 {  
 46 }
````
####[[RTXI Functions|MyPluginGUI RTXI Functions]] <a name="ssect3"></a>
Back to [top](#intro)
````
 48 void  
 49 MyPluginGUI::execute(void)  
 50 {  
 51   return;  
 52 }  
 53   
 54 void  
 55 MyPluginGUI::update(DefaultGUIModel::update_flags_t flag)  
 56 {  
 57   switch (flag)  
 58     {  
 59   case INIT:  
 60     period = RT::System::getInstance()->getPeriod() * 1e-6; // ms  
 61     setParameter("GUI label", some_parameter);  
 62     setState("A State", some_state);  
 63     break;  
 64   case MODIFY:  
 65     some_parameter = getParameter("GUI label").toDouble();  
 66     break;  
 67   case UNPAUSE:  
 68     break;  
 69   case PAUSE:  
 70     break;  
 71   case PERIOD:  
 72     period = RT::System::getInstance()->getPeriod() * 1e-6; // ms  
 73     break;  
 74   default:  
 75     break;  
 76   
 77     }  
 78   
 79 }  
````
####[[GUI Creation|MyPluginGUI GUI Creation]] <a name="ssect4"></a>
Back to [top](#intro)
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
100   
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
126   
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
200   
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
####[[Button Functions|MyPluginGUI Button Functions]] <a name="ssect5"></a>
Back to [top](#intro)
````
213 // functions designated as Qt slots are implemented as regular C++ functions  
214 void  
215 MyPluginGUI::aBttn_event(void){  
216   
217 }  
218   
219 void  
220 MyPluginGUI::bBttn_event(void){  
221   
222 }  
````

###Summary <a name="summary"></a>
Back to [top](#intro)

The purpose of this tutorial is to explain in detail the script used in MyPluginGUI and how it works. There are many components for RTXI, and this tutorial introduces a tiny fraction of them. Please feel free to email us at <info@rtxi.org> with any comments or questions with this tutorial, and we will make modifications to improve the helpfulness of the materials we provide. 