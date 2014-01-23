[[Back|https://github.com/RTXI/tutorials/wiki/MyPluginGUI-Base-Code#wiki-ssect2]]
###Members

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