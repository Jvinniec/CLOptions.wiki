There are several reasons that you may want to pass your options in a file instead of on the command line  
* You have MANY command line options. In this case, running your script multiple times is a little teadious if all you want to do is change a single parameter.
* You want to keep a record of what values you passed to your script. If you place your arguments in a file you can give the file some specific name that tells you how that run of your program was configured.
* Maybe you want to batch-submit many runs of your script, each with only a few parameters different. A text file that contains the shared values saves you the need to type out the similar options over and over and over again.

To do this, lets go back to the CLOptions implementation in the "[[Defining Command Line Arguments]]" tutorial section. I'll reproduce it here:

```cpp
// personaldetails_3.cpp

// compile with:
// g++ -std=c++11 -I../include personaldetails_3.cpp -o personaldetails_3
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
Now, lets say we want to be able to pass the values from a config file. Lets put the following into a text file with the file name "personaldetails_5.txt":
```
# personaldetails_5.txt

# This is how much the person weighs
Weight 345.678

# This is the name I want to give the person
Name Sally

# This is the age of the person
Age 56
```
Alright, so to make this work how does our script change?
```cpp
// personaldetails_5.cpp

// compile with:
// g++ -std=c++11 -I../include personaldetails_5.cpp -o personaldetails_5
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
So we only had to add ONE LINE of code! It's that simple!
```cpp
    options.AddConfigFileParam() ;
```

##Running the New Script##
Now we can run the script in the following way
```
$ ./personaldetails_5 -ConfigFile personaldetails_5.txt 
Filling from personaldetails_5.txt
Name  : Sally
Age   : 56
Weight: 345.678
```
Values which you provide in the text file can also be overridden by passing them on the command line:
```
$ ./personaldetails_5 -ConfigFile personaldetails_5.txt -Name Dave
Filling from personaldetails_5.txt
Name  : Dave
Age   : 56
Weight: 345.678
```
Additionally, you can configure `AddConfigFileParam()` to ignore lines that begin with a certain string. By default lines beginning with `#` are ignored, but you can change this to almost anything you want (see the next section on how to do this).

##More about `AddConfigFileParam()`##
The method `AddConfigFileParam()` actually potentially takes up to 4 arguments:
```cpp
void CLOptions::AddConfigFileParam(
     const std::string& param_name = std::string(),     // Command line argument name (default='ConfigFile')
     const std::string& param_descrip = std::string(),  // Description of argument (default provided)
     const std::string& default_val = std::string(),    // Default file to be used (default=none)
     const std::string& comment_var = "#") ;            // Lines beginning with this are ignored
```
All of the options have default values, but the ability is provided so you can tweak the argument to suit your own style. For instance, if instead you wanted the first argument to be `config` you can change the name of the argument by setting `AddConfigFileParam("config")` instead of leaving it empty. Want to ignore lines that begin with `@` instead of `#`? Just set `AddConfigFileParam("","","","@")` and it will still set all of the defaults.

##Updated Help Text##
The help text is also updated so that your user knows about this functionality:
```
$ ./personaldetails_5 -help

USAGE: ./personaldetails_5 [options]

AVAILABLE OPTIONS:
  -h, -help [no argument]
               Prints out this help information. 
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

Back to [[Tutorial]]