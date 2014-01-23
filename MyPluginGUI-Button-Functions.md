[[Back|https://github.com/RTXI/tutorials/wiki/MyPluginGUI-Base-Code#wiki-ssect5]]
###Button Functions

<a name="blocktop"></a>Jump to explanations for lines [214-217](#cexplain214) and [219-220](#cexplain219)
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

<a name="cexplain214"></a>[214-217](#blocktop4): This function, called aBttn_event, is left blank so that users can define it with whatever process is necessary. The function is called whenever aBttn, which is displayed in the GUI as a clickable button called "Button A", is clicked. 

<a name="cexplain219"></a>[219-221](#blocktop4): Same as aBttn_event, only that it is triggered when "Button B" is clicked.