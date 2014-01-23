[[Back|https://github.com/RTXI/tutorials/wiki/MyPluginGUI-Base-Code#wiki-ssect2]]
###Members
<a name="pagetop"></a>Jump to explanation for lines [20-24](#cexplain20), [26-30](#cexplain26), [32](#cexplain32), [34-35](#cexplain34), [38](#cexplain38), [39](#cexplain39), [40](#cexplain40), [41](#cexplain41), and [44](#cexplain44). 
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

<a name="cexplain20"></a>[20](#pagetop) `extern "C"` is implemented to prevent name-mangling by the C++ compiler. Normally, C++ uses name-mangling to allow many different definitions of an object with a same name. In other words, object names can be overloaded. Because this is a module, RTXI needs to load the dynamically-allocated module in memory. If the name gets mangled by the C++ compiler, then RTXI has to look for whatever that name was mangled into; however, RTXI cannot do this, meaning that it will be unable to find any name-mangled module. Therefore, we use `extern "C"`.  
<br></br>

<a name="cexplain26"></a>[26](#pagetop) `vars[]` is an array that contains instances of the `variable_t` struct, which is defined in DefaultGUIModel. `vars[]` is used to pass the variables to be handled within MyPluginGUI to the class's constructor. In the base code, there are two variables whose labels are respectively `GUI label` and `A State`. Each is separately instantiated within `vars[]`.

Each element added to `vars[]` must have at least three components:  
  1. string name - the label for the variable made visible in the GUI  
  2. string description - tooltip description displayed when the mouse hovers over the label  
  3. flags_t flags - the type for the variable, such as STATE, PARAMETER, INPUT, OUTPUT, COMMENT, etc. 

Note that the strings are of type `std::string`. Qt has it's own string implementation, called QString, so take care to not confuse ordinary C strings with them. Also note that the `flags_t` type is defined in `io.h`. It is an `unsigned long int` used within RTXI for input and output processing. Simply put, it is a method RTXI uses to define different types for variables that represent different components to be displayed by the GUI and/or processed by the module. 

Additional information about the type parameter can be added by using the `|` operator. Note that `|` here represents a bitwise OR operator. An explanation for the method and, perhaps more importantly, the rationale for this is best left for later, on line 157. What this additional information does is apply a data type to a variable within `vars[]`. In the base code for `GUI label`, the variable is of type `PARAMETER`, and ` | DOUBLE` means that the variable is a parameter of type `DOUBLE`, a data type that stores 8-byte floating point numbers. If we wanted integers, we would use `INTEGER` instead of `DOUBLE`. Also, note that `PARAMETER`, `INTEGER`, etc. are not native data types but instead are types defined within DefaultGUIModel, which is highlighted by their names being in all-caps. That is why the `DefaultGUIModel::` prefix must be appended.  
<br></br>

<a name="cexplain32"></a>[32](#pagetop) The GUI is made partly by iterating through all the elements of `vars[]` and appending a widget to the GUI window for each one. Because the `vars` array does not have a native count of the number of elements within, we create a variable called `num_vars` that stores that number. 

The size of the elements within are contingent on their types, so the `variable_t` type is used within the `sizeof()` command. Because the count of variables cannot change after the module is compiled and run within RTXI, `num_vars` is declared as static, meaning that it cannot be changed from within the program after it is initialized.  
<br></br>

<a name="cexplain34"></a>[34](#pagetop) This is the constructor for MyPluginGUI. It is called whenever the module is opened within RTXI, and it creates an instance of the class called `MyPluginGUI`. Because the constructor is being declared outside the header file (my_plugin_gui.h), the `MyPluginGUI::` prefix must be added so that the compiler knows that the function is a member of the MyPluginGUI class. This also applies to any other functions that are members of the MyPluginGUI class, such as `createGUI`. 

For clarity, my_plugin_gui.cpp is a C++ file that contains definitions for all the functions in the MyPluginGUI class. The structure and members of the class itself is specified in the header file, my_plugin_gui.h. It is conventional for files that contain class definitions to themselves be named after that class. The filename "my_plugin_gui.cpp" could be changed to anything as long as any dependencies are altered to reflect the changes.*

` : DefaultGUIModel("MyPluginGUI with Custom GUI", ::vars, ::num_vars)` is added at the end because MyPluginGUI is a class derived from DefaultGUIModel. DefaultGUIModel contains needed tools to implement a module for RTXI, and MyPluginGUI uses them. By default, when a base class constructor is called, the parent constructor is called as well, but without any arguments passed to it. For our purposes, we need to supply DefaultGUIModel() with the `vars` array and the `num_vars` variable. To pass them to the parent class, we use the syntax exemplified in the code. `::` simply means that the variables are declared in the global namespace, meaning that the variable is accessible from other parts of the program outside of MyPluginGUI. Generally, the `::` prefix is not needed and is often included for clarity. 
<br></br>

<a name="cexplain38"></a>[38](#pagetop): QWhatsThis is used to add help information to a module accessible from the help menu in RTXI. `add()` simply adds the text to the MyPluginGUI object.  
<br></br>

<a name="cexplain39"></a>[39](#pagetop): The `createGUI` function is defined on line 87 and will be explained later.  
<br></br>

<a name="cexplain40"></a>[40](#pagetop): The `update` function is defined on line 55.  
<br></br>

<a name="cexplain41"></a>[41](#pagetop): the `refresh` function is defined within DefaultGUIModel. Suffice it to say that it refreshes values in the GUI as they are changed.  
<br></br>

<a name="cexplain44"></a>[44](#pagetop): This is the destructor. Whenever an object is created, space for it is allocated in memory. When the object is no longer needed, it is deleted from memory by the destructor, freeing the space it occupied for use. For classes that are derived from another, the class constructor is called, and then the parent destructor is called. MyPluginGUI allocates memory through tools implemented by DefaultGUIModel, so it does not need to free any space itself. Therefore, its destructor is left blank, and the memory-freeing process is left entirely to DefaultGUIModel. 

Should a user, for instance, implement an additional window within MyPluginGUI, it would have to be unallocated by the MyPluginGUI destructor. If not, the space used up for storing information regarding the extra window would remain forever off-limits while RTXI is running. That would constitute a memory leak, and if enough space is lost, the program will crash. 
