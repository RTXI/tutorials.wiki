##Introduction
MyPluginGUI is starter code that enables users to quickly create gui applications to run when using RTXI. It is designed for user customization of events that are triggered by two built-in buttons. In the base, unaltered code, the built-in buttons have no function. Rather, function is assigned by the user. See the [[Add a Button]] tutorial for details. 

This tutorial is a line-by-line, detailed explanation of MyPluginGUI. The reader is assumed to have at least a limited background in programming to easily understand the entirety of this document. If you find explanations to be convoluted or in other ways inadequate, please email us at info@rtxi.org.

##Header File

>&nbsp;1&nbsp;&nbsp;&nbsp;/*  
&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;* This is a template header file for a user modules derived from  
&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;* DefaultGUIModel with a custom GUI.  
&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;*/  
&nbsp;5&nbsp;&nbsp;&nbsp;  
&nbsp;<a name="code6"></a>[6](#explain6)&nbsp;&nbsp;&nbsp;#include \<default_gui_model.h\>  
&nbsp;7&nbsp;&nbsp;&nbsp;  
&nbsp;<a name="code8"></a>[8](#explain8)&nbsp;&nbsp;&nbsp;class MyPluginGUI : public DefaultGUIModel  
&nbsp;9&nbsp;&nbsp;&nbsp;{  
10&nbsp;&nbsp;&nbsp;  
<a name="code11"></a>[11](#explain11)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Q_OBJECT  
12&nbsp;&nbsp;&nbsp;  
13&nbsp;&nbsp;&nbsp;public:  
14&nbsp;&nbsp;&nbsp;  
15&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MyPluginGUI(void);  
16&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;virtual  
17&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;~MyPluginGUI(void);  
18&nbsp;&nbsp;&nbsp;  
19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;void  
20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;execute(void);  
21&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;void  
22&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;createGUI(DefaultGUIModel::variable_t *, int);  
23&nbsp;&nbsp;&nbsp;  
24&nbsp;&nbsp;&nbsp;protected:  
25&nbsp;&nbsp;&nbsp;  
26&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;virtual void  
27&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;update(DefaultGUIModel::update_flags_t);  
28&nbsp;&nbsp;&nbsp;  
29&nbsp;&nbsp;&nbsp;private:  
30&nbsp;&nbsp;&nbsp;  
<a name="code31"></a>[31](#explain31)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double some_parameter;  
[32](#explain31)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double some_state;  
[33](#explain31)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;double period;  
34&nbsp;&nbsp;&nbsp;  
<a name="code35"></a>[35](#explain35)&nbsp;&nbsp;&nbsp;private slots:  
36&nbsp;&nbsp;&nbsp;// these are custom functions that can also be connected  
37&nbsp;&nbsp;&nbsp;// to events through the Qt API. they must be implemented  
38&nbsp;&nbsp;&nbsp;// in my_plugin_gui.cpp  
39&nbsp;&nbsp;&nbsp;  
<a name="code40"></a>[40](#explain40)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;void  
[41](#explain40)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;aBttn_event(void);  
[42](#explain40)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;void  
[43](#explain40)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;bBttn_event(void);  
44&nbsp;&nbsp;&nbsp;  
45&nbsp;&nbsp;&nbsp;};  
46&nbsp;&nbsp;&nbsp; 

````  
 1   /*  
 2    * This is a template header file for a user modules derived from  
 3    * DefaultGUIModel with a custom GUI.  
 4    */  
 5     
 6   #include <default_gui_model.h>  
 7     
 8   class MyPluginGUI : public DefaultGUIModel  
 9   {  
10     
11     Q_OBJECT  
12     
13   public:  
14     
15     MyPluginGUI(void);  
16     virtual  
17     ~MyPluginGUI(void);  
18     
19     void  
20     execute(void);  
21     void  
22     createGUI(DefaultGUIModel::variable_t *, int);  
23     
24   protected:  
25     
26     virtual void  
27     update(DefaultGUIModel::update_flags_t);  
28     
29   private:  
30     
31     double some_parameter;  
32     double some_state;  
33     double period;  
34     
35   private slots:  
36   // these are custom functions that can also be connected  
37   // to events through the Qt API. they must be implemented  
38   // in my_plugin_gui.cpp  
39     
40     void  
41     aBttn_event(void);  
42     void  
43     bBttn_event(void);  
44     
45   };  
46     
````


<a name="explain6"></a>[6](#code6): MyPluginGUI inherits from DefaultGUIModel, adding functions and overriding a few others. DefaultGUIModel is on its own a mechanism by which users can create their own plugins. MyPluginGUI simply obscures some of the more arcane functions and provides a more simplified programming experience. 

<a name="explain8"></a>[8](#code8): This is the beginning of the MyPluginGUI class definition.

<a name="explain11"></a>[11](#code11): Q_OBJECT is a Qt-specific macro used to insert code that is implements the signals and slots methods used for communication between different QObjects. QObjects are a basic class from which other Qt classes are derived. Basically, the Q_OBJECT macro indicates that the class is to be treated as a QObject. 

<a name="explain31"></a>[31-33](#code31): Theses vairables are not implemented in the code, but are there for users to use should they need to have a variable to store some parameter or state. Period refers to the rate of data acquisition, so "period" would be used if some user-made function utilized that information. These variables are entirely optional, and if desired, can be disregarded. 

<a name="explain35"></a>[35](#code35): "private slots:" is different from "private:". It is a Qt-specific definition for accessibility that applies solely to functions, variables, etc. that are to be connected to objects, events, etc. through the Qt API. 

<a name="explain40"></a>[40-43](#code40): For MyPluginGUI, there are two default functions. In the source file, they are connected to buttons so that when a user pushes a button in the GUI, one of the functions here is called. Any additional functions a user makes would have to be declared here for it to function properly through the Qt API. 

##Source Code

>&nbsp;1&nbsp;&nbsp;&nbsp;/\*  
&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;\* This is a template implementation file for a user module derived from  
&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;\* DefaultGUIModel with a custom GUI.  
&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;\*/  
&nbsp;5&nbsp;&nbsp;&nbsp;  
&nbsp;6&nbsp;&nbsp;&nbsp;#include \<my_plugin_gui.h\>  
&nbsp;7&nbsp;&nbsp;&nbsp;#include \<main_window.h\>  
&nbsp;8&nbsp;&nbsp;&nbsp;#include \<qgridview.h\>  
&nbsp;9&nbsp;&nbsp;&nbsp;#include \<qhbox.h\>  
&nbsp;10&nbsp;&nbsp;&nbsp;#include \<qhbuttongroup.h\>  
&nbsp;11&nbsp;&nbsp;&nbsp;#include \<qlabel.h\>  
&nbsp;12&nbsp;&nbsp;&nbsp;#include \<qlayout.h\>  
&nbsp;13&nbsp;&nbsp;&nbsp;#include \<qpushbutton.h\>  
&nbsp;14&nbsp;&nbsp;&nbsp;#include \<qtimer.h\>  
&nbsp;15&nbsp;&nbsp;&nbsp;#include \<qtooltip.h\>  
&nbsp;16&nbsp;&nbsp;&nbsp;#include \<qvalidator.h\>  
&nbsp;17&nbsp;&nbsp;&nbsp;#include \<qvbox.h\>  
&nbsp;18&nbsp;&nbsp;&nbsp;#include \<qwhatsthis.h\>  
&nbsp;19&nbsp;&nbsp;&nbsp;  
&nbsp;20&nbsp;&nbsp;&nbsp;extern "C" Plugin::Object *  
&nbsp;21&nbsp;&nbsp;&nbsp;createRTXIPlugin(void)  
&nbsp;22&nbsp;&nbsp;&nbsp;{  
&nbsp;23&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return new MyPluginGUI();  
&nbsp;24&nbsp;&nbsp;&nbsp;}  
&nbsp;25&nbsp;&nbsp;&nbsp;  
&nbsp;26&nbsp;&nbsp;&nbsp;static DefaultGUIModel::variable_t vars[] =  
&nbsp;27&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{  
&nbsp;28&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{ "GUI label", "Tooltip description", DefaultGUIModel::PARAMETER  
&nbsp;29&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| DefaultGUIModel::DOUBLE, },  
&nbsp;30&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{ "A State", "Tooltip description", DefaultGUIModel::STATE, }, };  
&nbsp;31&nbsp;&nbsp;&nbsp;  
&nbsp;32&nbsp;&nbsp;&nbsp;static size_t num_vars = sizeof(vars) / sizeof(DefaultGUIModel::variable_t);  
&nbsp;33&nbsp;&nbsp;&nbsp;  
&nbsp;34&nbsp;&nbsp;&nbsp;MyPluginGUI::MyPluginGUI(void) :  
&nbsp;35&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DefaultGUIModel("MyPluginGUI with Custom GUI", ::vars, ::num_vars)  
&nbsp;36&nbsp;&nbsp;&nbsp;{  
&nbsp;37&nbsp;&nbsp;&nbsp;  
&nbsp;38&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QWhatsThis::add(this, "\<p\>\<b\>MyPluginGUI\:\</b\>\<br\>QWhatsThis description.\</p\>");  
&nbsp;39&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;createGUI(vars, num_vars); // this is required to create the GUI  
&nbsp;40&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;update( INIT); // this is optional, you may place initialization code directly into the constructor  
&nbsp;41&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;refresh(); // this is required to update the GUI with parameter and state values  
&nbsp;42&nbsp;&nbsp;&nbsp;}  
&nbsp;43&nbsp;&nbsp;&nbsp;  
&nbsp;44&nbsp;&nbsp;&nbsp;MyPluginGUI::~MyPluginGUI(void)  
&nbsp;45&nbsp;&nbsp;&nbsp;{  
&nbsp;46&nbsp;&nbsp;&nbsp;}  
&nbsp;47&nbsp;&nbsp;&nbsp;  
&nbsp;48&nbsp;&nbsp;&nbsp;void  
&nbsp;49&nbsp;&nbsp;&nbsp;MyPluginGUI::execute(void)  
&nbsp;50&nbsp;&nbsp;&nbsp;{  
&nbsp;51&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return;  
&nbsp;52&nbsp;&nbsp;&nbsp;}  
&nbsp;53&nbsp;&nbsp;&nbsp;  
&nbsp;54&nbsp;&nbsp;&nbsp;void  
&nbsp;55&nbsp;&nbsp;&nbsp;MyPluginGUI::update(DefaultGUIModel::update_flags_t flag)  
&nbsp;56&nbsp;&nbsp;&nbsp;{  
&nbsp;57&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;switch (flag)  
&nbsp;58&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{  
&nbsp;59&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;case INIT:  
&nbsp;60&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;period = RT::System::getInstance()->getPeriod() * 1e-6; // ms  
&nbsp;61&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;setParameter("GUI label", some_parameter);  
&nbsp;62&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;setState("A State", some_state);  
&nbsp;63&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;  
&nbsp;64&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;case MODIFY:  
&nbsp;65&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;some_parameter = getParameter("GUI label").toDouble();  
&nbsp;66&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;  
&nbsp;67&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;case UNPAUSE:  
&nbsp;68&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;  
&nbsp;69&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;case PAUSE:  
&nbsp;70&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;  
&nbsp;71&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;case PERIOD:  
&nbsp;72&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;period = RT::System::getInstance()->getPeriod() * 1e-6; // ms  
&nbsp;73&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;  
&nbsp;74&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;default:  
&nbsp;75&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;break;  
&nbsp;76&nbsp;&nbsp;&nbsp;  
&nbsp;77&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
&nbsp;78&nbsp;&nbsp;&nbsp;  
&nbsp;79&nbsp;&nbsp;&nbsp;}  
&nbsp;80&nbsp;&nbsp;&nbsp;/*  
&nbsp;81&nbsp;&nbsp;&nbsp;&nbsp;* The following code is an example of how to overload the createGUI()  
&nbsp;82&nbsp;&nbsp;&nbsp;&nbsp;* function to generate a custom GUI. Sections of this code are copied  
&nbsp;83&nbsp;&nbsp;&nbsp;&nbsp;* from DefaultGUIModel.  
&nbsp;84&nbsp;&nbsp;&nbsp;&nbsp;*/  
&nbsp;85&nbsp;&nbsp;&nbsp;  
&nbsp;86&nbsp;&nbsp;&nbsp;void  
&nbsp;87&nbsp;&nbsp;&nbsp;MyPluginGUI::createGUI(DefaultGUIModel::variable_t *var, int size)  
&nbsp;88&nbsp;&nbsp;&nbsp;{  
&nbsp;89&nbsp;&nbsp;&nbsp;  
&nbsp;90&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;setMinimumSize(200, 300); // Qt API for setting window size  
&nbsp;91&nbsp;&nbsp;&nbsp;  
&nbsp;92&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//overall GUI layout with a "horizontal box" copied from DefaultGUIModel  
&nbsp;93&nbsp;&nbsp;&nbsp;  
&nbsp;94&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QBoxLayout *layout = new QHBoxLayout(this);  
&nbsp;95&nbsp;&nbsp;&nbsp;  
&nbsp;96&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//additional GUI layouts with "vertical" layouts that will later  
&nbsp;97&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// be added to the overall "layout" above  
&nbsp;98&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QBoxLayout *leftlayout = new QVBoxLayout();  
&nbsp;99&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//QBoxLayout *rightlayout = new QVBoxLayout();  
100&nbsp;&nbsp;&nbsp;  
101&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// this is a "horizontal button group"  
102&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QHButtonGroup *bttnGroup = new QHButtonGroup("Button Panel:", this);  
103&nbsp;&nbsp;&nbsp;  
104&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// we add two pushbuttons to the button group  
105&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QPushButton *aBttn = new QPushButton("Button A", bttnGroup);  
106&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QPushButton *bBttn = new QPushButton("Button B", bttnGroup);  
107&nbsp;&nbsp;&nbsp;  
108&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// clicked() is a Qt signal that is given to pushbuttons. The connect()  
109&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// function links the clicked() event to a function that is defined  
110&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// as a "private slot:" in the header.  
111&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QObject::connect(aBttn, SIGNAL(clicked()), this, SLOT(aBttn_event()));  
112&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QObject::connect(bBttn, SIGNAL(clicked()), this, SLOT(bBttn_event()));  
113&nbsp;&nbsp;&nbsp;  
114&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//these 3 utility buttons are copied from DefaultGUIModel  
115&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QHBox *utilityBox = new QHBox(this);  
116&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pauseButton = new QPushButton("Pause", utilityBox);  
117&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pauseButton->setToggleButton(true);  
118&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QObject::connect(pauseButton, SIGNAL(toggled(bool)), this, SLOT(pause(bool)));  
119&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QPushButton *modifyButton = new QPushButton("Modify", utilityBox);  
120&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QObject::connect(modifyButton, SIGNAL(clicked(void)), this, SLOT(modify(void)));  
121&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QPushButton *unloadButton = new QPushButton("Unload", utilityBox);  
122&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QObject::connect(unloadButton, SIGNAL(clicked(void)), this, SLOT(exit(void)));  
123&nbsp;&nbsp;&nbsp;  
124&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// add custom button group at the top of the layout  
125&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;leftlayout->addWidget(bttnGroup);  
126&nbsp;&nbsp;&nbsp;  
127&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// copied from DefaultGUIModel DO NOT EDIT  
128&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// this generates the text boxes and labels  
129&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QScrollView *sv = new QScrollView(this);  
130&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sv->setResizePolicy(QScrollView::AutoOneFit);  
131&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;leftlayout->addWidget(sv);  
132&nbsp;&nbsp;&nbsp;  
133&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QWidget *viewport = new QWidget(sv->viewport());  
134&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sv->addChild(viewport);  
135&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QGridLayout *scrollLayout = new QGridLayout(viewport, 1, 2);  
136&nbsp;&nbsp;&nbsp;  
137&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;size_t nstate = 0, nparam = 0, nevent = 0, ncomment = 0;  
138&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for (size_t i = 0; i < num_vars; i++)  
139&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{  
140&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (vars[i].flags & (PARAMETER | STATE | EVENT | COMMENT))  
141&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{  
142&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param_t param;  
143&nbsp;&nbsp;&nbsp;  
144&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.label = new QLabel(vars[i].name, viewport);  
145&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scrollLayout->addWidget(param.label, parameter.size(), 0);  
146&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.edit = new DefaultGUILineEdit(viewport);  
147&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;scrollLayout->addWidget(param.edit, parameter.size(), 1);  
148&nbsp;&nbsp;&nbsp;  
149&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QToolTip::add(param.label, vars[i].description);  
150&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QToolTip::add(param.edit, vars[i].description);  
151&nbsp;&nbsp;&nbsp;  
152&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (vars[i].flags & PARAMETER)  
153&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{  
154&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (vars[i].flags & DOUBLE)  
155&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{  
156&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.edit->setValidator(new QDoubleValidator(param.edit));  
157&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.type = PARAMETER | DOUBLE;  
158&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
159&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;else if (vars[i].flags & UINTEGER)  
160&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{  
161&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;QIntValidator *validator = new QIntValidator(param.edit);  
162&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.edit->setValidator(validator);  
163&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;validator->setBottom(0);  
164&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.type = PARAMETER | UINTEGER;  
165&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
166&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;else if (vars[i].flags & INTEGER)  
167&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{  
168&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.edit->setValidator(new QIntValidator(param.edit));  
169&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.type = PARAMETER | INTEGER;  
170&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
171&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;else  
172&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.type = PARAMETER;  
173&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.index = nparam++;  
174&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.str_value = new QString;  
175&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
176&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;else if (vars[i].flags & STATE)  
177&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{  
178&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.edit->setReadOnly(true);  
179&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.edit->setPaletteForegroundColor(Qt::darkGray);  
180&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.type = STATE;  
181&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.index = nstate++;  
182&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
183&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;else if (vars[i].flags & EVENT)  
184&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{  
185&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.edit->setReadOnly(true);  
186&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.type = EVENT;  
187&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.index = nevent++;  
188&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
189&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;else if (vars[i].flags & COMMENT)  
190&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{  
191&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.type = COMMENT;  
192&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;param.index = ncomment++;  
193&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
194&nbsp;&nbsp;&nbsp;  
195&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;parameter[vars[i].name] = param;  
196&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
197&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}  
198&nbsp;&nbsp;&nbsp;  
199&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// end DO NOT EDIT  
200&nbsp;&nbsp;&nbsp;  
201&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// add the 3 utility buttons to the bottom of the layout  
202&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;leftlayout->addWidget(utilityBox);  
203&nbsp;&nbsp;&nbsp;  
204&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// layouts can contain other layouts. if you added components to  
205&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// "rightlayout" and added "rightlayout" to "layout," you would  
206&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;// have left and right panels in your custom GUI.  
207&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;layout->addLayout(leftlayout);  
208&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;//layout->addLayout(rightlayout);  
209&nbsp;&nbsp;&nbsp;  
210&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;show(); // this line is required to render the GUI  
211&nbsp;&nbsp;&nbsp;}  
212&nbsp;&nbsp;&nbsp;  
213&nbsp;&nbsp;&nbsp;// functions designated as Qt slots are implemented as regular C++ functions  
214&nbsp;&nbsp;&nbsp;void  
215&nbsp;&nbsp;&nbsp;MyPluginGUI::aBttn_event(void){  
216&nbsp;&nbsp;&nbsp;  
217&nbsp;&nbsp;&nbsp;}  
218&nbsp;&nbsp;&nbsp;  
219&nbsp;&nbsp;&nbsp;void  
220&nbsp;&nbsp;&nbsp;MyPluginGUI::bBttn_event(void){  
221&nbsp;&nbsp;&nbsp;  
222&nbsp;&nbsp;&nbsp;}  

<!--
==Lines 1-49==

6 Include the header file described previously. 

7 /<main_window.h\> 

8 <qgridview.h> is used to orient objects in a grid structure. The functions in this package essentially allow users to define a grid to use to orient different widgets. 

9 <qhbox.h> is a class that creates QHBox objects that orgainize child widgets in a horizontal row.

10 <qhbuttongroup.h> works similarly to <qhbox.h> except that it is intended to contain buttons, which are themselves definined in another Qt package.

11 <qlabel.h> contains functions that enable users to embed text into a GUI. 

12 <qlayout.h> has functions that allows customization of where buttons, windows, etc. are located

13 <qpushbutton.h> is a class that creates buttons in the GUI that are animated to be depressed/pushed down when clicked. 

14 <qtimer.h> contains functions that can be used for benchmarking purposes. It's used within default_gui_model to time screen refreshing.

15 <qtooltip.h> allows users to add tooltips to QObjects and their derivatives. (Tooltips are messages that are displayed when a mouse hovers over something. In many GUIs, for example, hovering the mouse over something like 'Open' or 'Save' will cause a small message to appear explaining what the option over which the mouse hovers does. Those messages are tooltips.)

16 <qvalidator.h> checks for values entered into widgets to ensure they match the underlying specifications.

17 <qvbox.h> operates identically to <qhbox> except that this class orients child widgets in a vertical column. 

18 <qwhatsthis.h> provides help text and informations to users about different widgets when the code is run.

20 extern "C" is implemented to prevent name-mangling by the C++ compiler. Normally, C++ uses name-mangling to allow many different definitions of an object with a same name. In other words, object names can be overloaded. Because this is a module, RTXI needs to load the dynamically-allocated module in memory. If the name gets mangled by the C++ compiler, then RTXI has to look for whatever that name was mangled into; however, RTXI cannot do this, meaning that it will be unable to find any name-mangled module. Therefore, we use extern "C". 

26 vars is an array that contains instances of the variable_t struct, which is definied in DefaultGUIModel. vars is used to pass the variables to be handled within MyPluginGUI to the class's constructor. In the base code, there are two variables whose labels are respectively "GUI label" and "A State". Each is separately instantiated within the vars array, and the instantiations all contain three elements: a GUI label, a tooltip description (the message that appears when the mouse hovers over the label), and the variable's type. 

Each element added to the vars array must have at least three components:
 A) string name - the label for the variable made visible in the GUI
 B) string description - tooltip description displayed when the mouse hovers over the label
 C) flags_t flags - the type for the variable, such as STATE, PARAMETER, INPUT, OUTPUT, COMMENT, etc. 

Note that the strings are of type std::string. Qt has it's own string implemenetation, so take care to not confuse ordinary C strings with them. Also note that the flags_t type is defined in io.h. It is an unsigned long int used within RTXI for input and output processing. Simply put, it is a method RTXI uses to define diffent types for variables that represent different components of a GUI. 

Additional information about the type parameter can be added by using the | operator. Note that | here represents a bitwise OR operator. An explanation for the method and, perhaps more importantly, the rationale for this is best left for later, on line 157. What this additional information does is apply a data type to a variable within vars. In the base code for "GUI label", the variable is of type PARAMETER, and " | DOUBLE" means that the variable is type DOUBLE and stores 8-byte floating point numbers. If we wanted integers, we would use INTEGER instead of DOUBLE. Also, note that the types are not native data types but instead are types defined within DefaultGUIModel, which is highlighted by their names being in all-caps. That is why the DefaultGUIModel:: prefix must be appended. 

32 The GUI is made partly by iterating through all the elements of vars and appending a widget to the GUI window for each one. Because the vars array does not have a native count of the number of elements within, we create a variable called num_vars that stores that number. 

The size of the elements within are contingent on their types, so the variable_t type is used within the sizeof() command. Because the count of variables cannot change after the module is compiled and run within RTXI, it num_vars is declared as static, meaning that it cannot be changed from within the program after it is initialized.

CONSTRUCTOR 34
34 This is the constructor for MyPluginGUI. It is called whenever the module is opened within RTXI, and it creates an instance of the class called MyPluginGUI. Because the constructor is being declared outside the header file (my_plugin_gui.h), the MyPluginGUI:: prefix must be added so that the compiler knows that the function is a member of the MyPluginGUI class. This also applies to any other functions that are implemented by the MyPluginGUI class. 

*
Just in case anything is unclear, my_plugin_gui.cpp is a c++ file that contains definitions for all the functions in the MyPluginGUI class. The structure and members of the class itself is specified in the header file, my_plugin_gui.h. It is conventional for files that contain class definitions to themselves be named after that class. The filename "my_plugin_gui.cpp" could be changed to anything as long as any dependencies are altered to reflect the changes.
*

" : DefaultGUIModel("MyPluginGUI with Custom GUI", ::vars, ::num_vars)" is added at the end because MyPluginGUI is a class derived from DefaultGUIModel. DefaultGUIModel contains the needed tools to implement a module for RTXI, and MyPluginGUI uses them. By default, when a base class constructor is called, the parent constructor is called as well, but without any arguments passed to it. For our purposes, we need to supply DefaultGUIModel() with the vars array and the num_vars variable. To pass them to the parent class, we use the syntax exemplified in the code. 

38: QWhatsThis is used to add help information to a module accessible from the help menu in RTXI. add() simply adds the text to the MyPluginGUI object. 

39: The createGUI function is defined on line 87 and will be explained later. 

40: The update function is defined on line 55.

41: the refresh function is defined within DefaultGUIModel. Suffice it to say that it refreshes values in the GUI as they are changed. 

END CONSTRUCTOR

44: This is the destructor. Whenever an object is created, space for it is allocated in memory. When the object is no longer needed, it is deleted from memory by the destructor, freeing the space it occupied for use. For classes that are derived from another, the class constructor is called, and then the parent destructor is called. MyPluginGUI allocates memory through tools implemented by DefaultGUIModel, so it does not need to free any space itself. Therefore, its destructor is left blank, and the memory-freeing process is left entirely to DefaultGUIModel. 

Should a user, for instance, implement an additional window within MyPluginGUI, it would have to be unallocated by the MyPluginGUI destructor. If not, the space used up for storing information regarding the extra window would remain forever off-limits while RTXI is running. This loss of space is called a memory leak, and if enough space is lost in this manner, the program will crash. 

49: execute is used when MyPluginGUI needs to modify data within RTXI. The real-time system takes samples at a certain rate, and with each period it calls the execute function. This enables users to alter real-time data, and with the use of INPUT and OUTPUT parameters in the vars array, they process and produce real-time signals. Functions that do this can be defined outside the execute function as long as they are called within it.

The execute function does not have any definition to begin with. When called, it immediately returns nothing back to whatever called it. The user is free to add functionality to it. 

==Lines 50-100==

55: The update function is the mechanism by which the GUI buttons and any displayed values are modified. Whenever the system detects an event in the GUI, such as a value changing or a user pushing a button, it puts up a flag, coincidentally called "flag", with a type associated with the change that occurred. 

The update function contains a switch structure, which is a logical tool implemented within C and many, many other languages. Essentially, switch statements function by operating on some sort of flag whose value determines some sort of response. For each possible value of the flag, the user can specify some sort of response. The responses are made by using:

case SOME_VALUE:
   ... desired response ...;
   break;

For undefined responses, the user can specify default behavior by using "default:" instead of "case SOME_VALUE:". 

The base code contains five definied cases: INIT, MODIFY, UNPAUSE, PAUSE, PERIOD, and EXIT. 
 A) INIT is used when the program is initialized. It is optional, and is called only on line 40.
 B) MODIFY is used when a parameter in the GUI is changed by the user. In the base code, the "GUI label" parameter is displayed in the GUI as a label that says "GUI label" followed by a text box containin a floating point value that the user can modify by typing in a value. When a value is typed in, the MODIFY flag goes off, the update function is called, and the changed value is extracted, converted to std::double, and stored in some_parameter. 
 C) UNPAUSE's function is, as one may easily guess, to indicate when the user hits the pause button on the GUI to unpause the module. 
 D) PAUSE means the user paused the module. 
 E) PERIOD is used when the period of the real-time system is altered. 
 F) EXIT causes the module to close. 

Again, these flags are specific to RTXI. The way they are implemented will not be explained here. 

CREATE_GUI - This code is VERY representative of Qt3 and NOT Qt4 and higher. Boxes and windows are implemented very differently in Qt4. 

86: This is the script that generates the actual GUI display. It is an overloaded instance of the createGUI function from DefaultGUIModel, meaning that the compiler ignores the way the createGUI function is implemented in the parent class DefaultGUIModel in lieu of the definition here in MyPluginGUI.

90: setMinimumSize sets the minimum size in pixels for the window. This prevents the user from resizing the window to anything smaller than 200x300. 

94: "layout" is a pointer of type QBoxLayout, and it points to a QHBoxLayout object. Because QHBoxLayout inherits from QBoxLayout, there is no error. Pointers in C++ can be of the base class and still point to derived classes. QHBoxLayout indicates the layout of things to be added to the window: a horizontally-oriented group. The "new" part of the line tells the compiler to allocate memory for the object, and the constructor only requires the pointer for the parent object. The module itself is the parent widget, so the keyword "this" is used. 

The effect of this line is for the main window for MyPluginGUI to be subdivided into horizonal windows. Qt has been left to handle sizing and spacing under the hood. The following lines will add content to the horizontally-oriented subwindows. This will all be detailed as they occur in the code. 

98: The base code is implemented so that leftlayout denotes the left side of "layout", the QHBoxLayout defined earlier. leftlayout is a pointer to a QVBoxLayout object, which basically orients inserted objects vertically. Another possible QVBoxLayout pointer one could define is rightlayout. It is not implemented or included here, so any definition of it is left to the user. The idea is for MyPluginGUI is to enable users to add whatever they want to the right part of the main window set by the pointer "layout" and display it as they see fit. In the lines below, we will create a few objects that will all be added to leftlayout.

Note that "rightlayout" does not have to be named "rightlayout". It is simply called that here for conceptual symmetry. If s/he wants, a user can add several windows to the right of "leftlayout". 

Also note that the only reason "leftlayout" is placed on the left is because it is added to "layout" first. Anything added to a layout is oriented in the order in which they are added. A horizontal layout adds things from left to right, and a vertical one orients things top to bottom. 

==Lines 101-148==

102. A QHButtonGroup pointer called "bttnGroup" points to an object that will contain some buttons for one of the windows. As one may guess, it is a layout object that places buttons in a horizontal row. The QHButtonGroup contructor requires the name of the object and the parent widget. 

105-106: This bit adds two buttons to the QHButtonGroup pointed to by "bttnGroup". These buttons are referenced by the pointers "aBttn" and "bBttn", and they are instances of QPushButton. QPushButton is a Qt-defined class that displays a button that is animated to get pushed down when a user clicks it. 

111-112: connect() is a function used to implement Qt's signals and slots mechanism. It is basically how Qt objects talk to one another. They can emit a SIGNAL(), which can be references to numerical values, states of GUI buttons, clicks of menubar options, etc., that are triggered by an event and sent to another object's SLOT(), which allows the object to act on the signal sent by another. For example, suppose there is a QMenuBar object that has an option "Close". One can connect the signal sent when a use clicks on the "Close" option to the exec() or quit() function of the parent object, closing the entire window and all its components. 

"SIGNAL" and "SLOT" are Qt-defined macros, as are the "Q_OBJECT", "signals", and "slots" words defined in the header file. A macro in generic C/C++ cases are identifiers that tell the preprocessor to replace the identifier with actual C++ code. The macros used in Qt are similar in that they represent identifiers that are replaced with actual code for the compiler to process, but they differ in that the replacement is not handled by the preprocessor. Rather, these macros are replaced by Qt's meta-object compiler, aka moc. The exact definitions of each macro can be found in the Qt source code in qtobjectdefs. Not much more detail will be provided here, but if curious, the link below leads to a thorough explanation of the process. Keep in mind that it refers to Qt5, but the meta-object compiler information is still applicable. 
www.woboq.com/blog/how-qt-signals-slots-work.html

Here, connect is used to connect the signal sent when a QPushButton is clicked to the function "aBttn_event", which is a member function of the MyPluginGUI class. The syntax for the connect function is as follows:

QObject::connect(Pointer to object emitting signal, SIGNAL(the signal), pointer to receiving object, SLOT(response to signal))

It should be noted that the arguments to SIGNAL and SLOT here are member functions of the objects to which their respective pointers point. 

115: This the creation of a QHBox called "utilityBox" that will contain buttons that allow users to pause and close the module and tell it when a paramter is to be modified. 

116: This QPushButton will be part of utilityBox. It is set to True when the module is loaded so that the module will start out paused, and it's connected to the pause() function that implements pausing for the module. This button can be toggled on or off, so toggled(bool) is used instead of clicked(). If clicked() were used, the module would only pause for however long it took to process the instant the button was clicked, and then the module would resume. 

119: "Modify" is another button that allows the user to tell MyPluginGUI that a value has been changed. Whenever a user changes a parameter by typing it in, the change, though displayed in the GUI, will not be recorded in the program itself until the "Modify" button is pressed. The button returns a clicked() signal and connects it to the modify() function. 

121: "Unload" closes the module and removes it from the RTXI workspace. Hence, clicking it triggers the exit() function. 

125: "leftlayout", the child of "layout" which was defined earlier, is added to "bttnGroup". This is done through the addWidget function, which is a member of the QBoxLayout class, which adds a QWidget, the base class for QPushButton, to a QLayout. 

NOTE: lines 129-135 are very specific to Qt3. The things they implement are done differently in Qt4, so keep that in mind if using RTXI v2.0 or greater. 

129: "sv" is a pointer to a QScrollView object. QScrollView is a class that creates a scrollable area. What this means is that when the elements within the window exceed the size of the window, horizontal and/or vertical scrollbars appear that enable users to view all the content without resizing the elements contained in the window. 

QScrollView has four children, the scollable window (i.e. the viewport), the horizontal scrollbar, the vertical scrollbar, and the central widget, which is a small element that connects the horizontal and vertical scrollbars at the corner where they meet. 

Once defined, the dimensions for "sv" and its resizing policies can be set. The setResizePolicy() function specifies how the widget can resize itself. The option provided here, "AutoOneFit", makes the window fit any widget within as long as there is only one. If there are more, the options are not specified, and QScrollView reverts to default behavior. 

Once the QScrollView is set, objects can be added to it, and it can be added to other objects, too.

131: Here, "sv" is added to "leftlayout". Recall that "leftlayout" is a pointer to a QVBoxLayout, so the "sv" will be displayed below "utilityBox". 

133: The window that contains the scrollable content in "sv" is its viewport. It can be called by the viewport() function, which returns the address of the viewport object. Here it is called and its return value stored in a QWidget object deigned to be named "viewport", for clarity. 

134: In order for changes to "viewport"'s members to be reflected in "sv", the addChild function is called. addChild() is the function that adds things to a widget. It is similar to addLayout, but it only takes widgets as arguments. addLayout only take layouts. 

135: QGridLayout is another type of QLayout. Unlike the two encountered previously, QVBoxLayout and QHBoxLayout, QGridLayout creates a grid with areas where widgets can be inserted. Each area is denoted by a set of coordinates, and it is possible for windows to occupy more than one area, making this layout an effective means of controlling and customizing displays. 

QGridLayout's constructor takes the pointer to the parent widget, which in the case of "scrollLayout" is the pointer called "viewport". The second argument is the intial number of rows. The third is the initial number of columns. More rows and columns will be added to "scrollLayout" as they are appended to QGridLayout via the addWidget function. 

137: The following parameters are counters for different data types contained in the vars array.
 A) nstate = number of STATE variables
 B) nparam = number of PARAMETER
 C) nevent = number of EVENT
 D) ncomment = number of COMMENT

As each data type is not native to C++, the variables are declared as type size_t. size_t is a generic type that denotes the size of any object. 

138: This for loop iterates over all the elements of the vars array and creates GUI objects to be stored in scrollLayout. 

140: This if statement checks the elements of vars to see if certain criteria are met. If so, then the script enclosed in the curly brackets following the if statement will be executed. If not, then it is ignored. The first check The if statement also checks the elements of vars to see if they are types PARAMETER, STATE, EVENT, or COMMENT. Note that there is no search for types INPUT or OUTPUT. This means that any incoming or outgoing signals with other objects within RTXI connected to MyPluginGUI will not be displayed in the GUI itself. 

142: param is an object of type param_t. param_t is a struct that contains five elements:
 A) QLabel * label - the text string that appears as the name of the object in the GUI
 B) DefaultGUILineEdit * edit - the text window object where users enter changes to parameters
 C) IO::flags_t type - indicator for the data type of a variable, such as PARAMETER or STATE
 D) size_t index - counter used to index the object based on how many of the same type have been counted
 E) QString * str_value - stores the value of the object as a QString

param_t is used for defining elements to be loaded into the GUI. Each element appears as a QLabel next to a DefaultGUILineEdit object. An explanation for the geometry is provided below.

When the GUI is running, users are able to enter values into the DefaultGUILine edit window and change them. When such a change occurs, the new value is checked to see if it's a valid input. If so, it is then converted to a QString and stored in str_value. 

144: This line assigns a QLabel to the label variable within param. The "." operator in "param.label" causes assignment to the "label" member of the param_t struct. The QLabel constructor takes as input either a QString or standard string followed by the pointer of the parent widget. As the window is being added to the viewable area of sv, the parent object is the QWidget "viewport". Regarding the first parameter, the string, remember that vars is an array of variable_t structs. Each struct has two strings and a flag as members. The name of a particular variable_t object is stored in name, so to get the name of all objects in vars, one uses vars[i].name, where i is the iterator that iterates from 0 to the length of the vars array. 

145: The newly defined QLabel is now added to scrollLayout. The grid coordinate system for QGridLayout sets (0,0) as the top left corner, and the first number in the pair is the row and the second the column. Because labels are here intended to be on the left, param.label is placed at (0,0). The row coordinate is determined by parameter.size(). "parameter" is a vector defined in workspace.cpp that stores parameter_t structs, and vectors are C++ are arrays with changeable size. As the loop iterates, all the vars elements that pass the if check on line 140 will be stored in "parameter". Coordinates are set using the vector's size() member function. 

Note that with the base code alone, the iterator itself could be used to set the coordinates for the widgets. Be aware, though, that if there were any variable_t structs whose flags member was INPUT or OUTPUT, they would not be added to the GUI because of the if statement on line

140. That means that if INPUTs or OUTPUTs were present, the iterator cannot be used, as the length of the vars array will not match the number of variable_t elements that pass the if check on 140. 

146: This line operates more or less the same as line 144. The difference is that the "edit" member of param is being filled with a DefaultGUILineEdit object. 

147: The DefaultLineEdit object created in 146 is added to the grid. It's in the same row, but in the second column. 

==Lines 149-198==

149-150: The tooltip description of each QLabel set to be the tooltip string in the "description" member of a variable_t struct. The add function that is called takes first the object to which the tooltip is to be applied and then the tooltip description string itself as arguments. The same tooltip is provided for the QLabel and the DefaultGUILineEdit objects. 

152: This series of if statements is used to determine the type of variable being displayed and to execute the appropriate behavior. The first checks whether the "flags" member of an element of vars matches PARAMETER. 

The PARAMETER, STATE, EVENT, etc. types are not actual data types but are hex numbers set in io.h, default_gui_model.h, and workspace.h. That is why the bitwise AND operator (&) is used and not something else, such as "==". The if statement checks whether the objects flag, which is a hex number, matches PARAMETER, another hex number, using a bitwise AND. Each possible label is a hex number with a single non-zero bit. The position of the non-zero bit corresponds to a given type. For example, 0x1 == INPUT and 0x2 == OUTPUT. For inputs of type PARAMETER, the addition of a type uses a bitwise OR that adds an additional non-zero bit that is unique to a given type, such as DOUBLE. The utility of this is demonstrated in line 154.

154: If the object is of type PARAMETER, then this line and the following if statements are executed. The "flags" variable, which line 152 determined to be of type PARAMETER, is checked to see if it is a DOUBLE using a bitwise AND. As AND is a unique hex number, the returned value is non-zero only if the same bit is non-zero in flags. Recall that DOUBLE is set with a bitwise OR. If a nonzero value is returned, then the if block executes. If not, it is ignored. 

156: param.edit is of type DefaultGUILineEdit, and the setValidator function is used to check whether any user input into the line editor is valid. Here, any double is a valid input, so a new QDoubleValidator object is attached to param.edit. 

157: An addition step is added here to set the data type. It could be accomplished elsewhere, and it could also have been copied from vars[i].flags. 

159-164: Performs the same checking method for an UINTEGER, which is meant to stand for unsigned integer. The minimum value for an unsigned integer is 0, and this is mimicked in Qt by using QIntValidator to ensure incoming values are integers, and then using setBottom(0) to set the minimum valid integer value to 0. 

166-169: This check is for signed integers, so setBottom isn't needed. 

172: If no data type is specified, then the parameter type defaults to just PARAMETER. This means that users can input anything in that variable's line editor. Strings, integers, floating point numbers, etc. are all accepted, and none are validated. 

173-174: The parameter index is incremented up by 1, and the "str_value" member is set as an undefined QString. 

176-181: This block checks whether a variable is a STATE. STATE variables are fixed at initiation so that users cannot change them when the module is running. The intitial value appears in a DefaultGUILineEdit box. setReadOnly(true) ensures that the value within the box, which is the value of the state, cannot be changed, and setPalleteForegroundColor(Qt::darkGrey) sets the color of the textbox to darker shade than the rest of the box. 

??????????183-187: DefaultGUIModel's EVENT types are also read-only. They differ from STATEs in that changes to them are implemented once. After the first change, they are set like STATES.

189-192: This final block checks whether the parameter is a comment. COMMENTs are, as of 1/15/14, unimplemented. They are intended to be notepads that appear when the module is run so that users can write notes that they can save to read and edit in different sessions. 

??????????195: Once the if statements are executed, the param created at the beginning of the loop on line 142 is added to the parameter array. 

==Lines 199-222==

202: This line adds the utilityBox widget, which contains the "Pause", "Modify", and "Unload" QPushButton widgets, to leftlayout. Recall that leftlayout is a QVBoxLayout, and utilityBox is the third thing that has been added to it, so the box containing the "Pause", "Modify", and "Unload" will be added to the bottom of the MyPluginGUI GUI. 

207: Now, we add leftlayout to layout, the initial QHBoxLayout that represents the layout of the entire module. 

210: By default, in Qt, any windows that are created are hidden unless the function show() is used. 

214-217: This function, called aBttn_event, is left blank so that users can define it with whatever process is necessary. The function is called whenever aBttn, which is displayed in the GUI as a clickable button called "Button A", is clicked. 

219-221: Same as aBttn_event, only that it is triggered when "Button B" is clicked.
-->