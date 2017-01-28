**NOTE:** This describes a feature that was added in the v1.2.1 release and may not be present in releases prior to that.

Another common way of providing command line options is to provide both a long form (multiple characters) or a short form (single character) method for passing the parameters to a program. This is also possible

```cpp
// compile with:
// g++ -std=c++11 -I../include short_options_example.cpp -o short_options_example

#include <stdio.h>
#include <iostream>
#include "CLOptions.h"

/********************************************
 * Forward declarations
 ********************************************/
void PrintDetails(std::string name, int age, double weight) ;
CLOptions DefineOptions() ;

/********************************************
 * Main
 ********************************************/
int main(int argc, char** argv)
{
    // Define the command line options and parse the command line
    CLOptions options = DefineOptions() ;
    if (options.ParseCommandLine(argc, argv)) return 0 ;
    
    // Print the persons details
    PrintDetails(options.AsString("Name"),
                 options.AsInt("Age"),
                 options.AsDouble("Weight")) ;
    
    return 0 ;
}

/********************************************
 * Define the command line options
 ********************************************/
CLOptions DefineOptions()
{
    // Define the command line arguments
    CLOptions options ;
    options.AddStringParam("n,Name","This is the person's name.","") ;
    options.AddIntParam("a,Age","The age of the person in years",0) ;
    options.AddDoubleParam("w,Weight","The weight of the person in pounds.",0.0);
    options.AddVersionInfo("short_options_example v1") ;
    return options ;
}

/********************************************
 * Print the results
 ********************************************/
void PrintDetails(std::string name, int age, double weight)
{
    std::cout << "Name  : " << name << std::endl;
    std::cout << "Age   : " << age << std::endl;
    std::cout << "Weight: " << weight << std::endl;
    return ;
}
```
In the above, each parameter definition in the 'DefineOptions()' method specifies the short form of the parameter (specified by a single character), followed by the long form of the parameter separated by a single comma. The help text now reads:
```
USAGE: ./short_options_example [options]

AVAILABLE OPTIONS:
  -h, --help [no argument]
               Prints out this help information. 
  -v, --version [no argument]
               Print version information and exit. 
  -w, --Weight [double, default=0.000000]
               The weight of the person in pounds. 
  -a, --Age [int, default=0]
               The age of the person in years 
  -n, --Name [string, default=]
               This is the person's name. 
```
It is important to note that if any parameter is given a short form, then the long form of ANY parameter MUST be passed with a double dash (as in the help text above). If no parameter is given a short form, then either a single dash or a double dash can be used in front of the parameter name.

Note that the short variables `v` and `h` are reserved for the version handling and printing the help information, respectively. If changing the short form for these is desired, submit an issue and I'll look into it.

Back to [[Tutorial]]