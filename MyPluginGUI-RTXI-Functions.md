[[Back|https://github.com/RTXI/tutorials/wiki/MyPluginGUI-Base-Code#wiki-ssect3]]
###RTXI Functions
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