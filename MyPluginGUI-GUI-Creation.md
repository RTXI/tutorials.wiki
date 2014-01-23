[[Back|https://github.com/RTXI/tutorials/wiki/MyPluginGUI-Base-Code#wiki-ssect4]]
###GUI Creation <a name="pagetop"></a> 
createGUI is the most involved function provided in MyPluginGUI, and as such, this explanation is split into several subsections. 
###Table of Contents
1. [Setting Initial Layouts](#guisect1) (80-100)
2. [Create Button Groups] (#guisect2) (100-126)
3. [Create GUI for Variables] (#guisect3) (127-200)
4. [Add Widgets and Show Window] (#guisect4) (201-211)

###Setting Initial Layouts <a name="guisect1"></a>
Back to [top](#pagetop)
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
### Create Button Groups <a name="guisect2"></a>
Back to [top](#pagetop)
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
###Add Widgets and Show Window <a name="guisect4"></a>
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

