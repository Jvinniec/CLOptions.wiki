**NOTE:** This describes a feature that was added in the v1.2.0 release and may not be present in releases prior to that.

Another common command line option is the ability to print version information about a script by passing the `-v` or `-version` command line option. To get this ability, we only need to add one line to our code.

```cpp
// personaldetails_6.cpp

// compile with:
// g++ -std=c++11 -I../include personaldetails_6.cpp -o personaldetails_6
#include <iostream>
#include <string>
#include "CLOptions.h"

void PrintDetails(std::string name, int age, double weight)
{
    std::cout << "Name  : " << name << std::endl;
    std::cout << "Age   : " << age << std::endl;
    std::cout << "Weight: " << weight << std::endl;
    return ;
}

int main (int argc, char** argv)
{
    // Define the command line arguments
    CLOptions options ;
    options.AddStringParam("Name","This is the person's name.","") ;
    options.AddIntParam("Age","The age of the person in years",0) ;
    options.AddDoubleParam("Weight","The weight of the person in pounds.",0.0);
    options.AddConfigFileParam() ;
    options.AddVersionInfo("personaldetails v6") ;   // <-- THIS IS THE ADDED LINE
    
    // Parse the command line options
    if (options.ParseCommandLine(argc, argv)) {
        return 0 ;
    }
    
    // Print the persons details
    PrintDetails(options.AsString("Name"),
                 options.AsInt("Age"),
                 options.AsDouble("Weight")) ;
    
    return 0 ;
}
```
The added line is
```cpp
options.AddVersionInfo("personaldetails v6") ;
```
The new line specifies the text that will be printed to the screen when the version information is requested by passing the appropriate command line options `-v` or `-version` (note that `--version` will also work). The help text now reads
```
USAGE: ./tutorial/personaldetails_6 [options]

AVAILABLE OPTIONS:
  -h, -help [no argument]
               Prints out this help information. 
  -v, -version [no argument]
               Print version information and exit. 
  -Weight [double, default=0.000000]
               The weight of the person in pounds. 
  -Age [int, default=0]
               The age of the person in years 
  -ConfigFile [string, default=]
               Configuration file containing options (will be overridden by 
               values passed on the command line). 
  -Name [string, default=]
               This is the person's name. 
```
The version information can be changed in the following manner
```cpp
// text_to_be_printed = text that will output to screen
// param_name = long form of the command line argument (default is 'version')
// param_descrip = description printed when the '-h' or '-help' is requested
void AddVersionInfo(const std::string& text_to_be_printed = "version text not set",
                    const std::string& param_name = "",
                    const std::string& param_descrip = "");
```
Note that `-v` is reserved for the version handling and this short form cannot currently be changed. If changing the short form is desired, submit an issue and I'll see what I can do.

Back to [[Tutorial]]