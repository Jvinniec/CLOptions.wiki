In order to walk you through the process of adding command line arguments, lets use a simple example.

###Basic script###
Let's start with a basic script that prints the information of a generic person named dave.
```cpp
// personaldetails_1.cpp

#include <iostream>
#include <string>

void PrintDetails(std::string name, int age, double weight)
{
    std::cout << "Name  : " << name << std::endl;
    std::cout << "Age   : " << age << std::endl;
    std::cout << "Weight: " << weight << std::endl;
    return ;
}

int main (int argc, char** argv)
{
    // Define some personal details
    std::string name = "Dave" ;
    int age = 33 ;
    double weight = 167.5 ;
    
    // Print the persons details
    PrintDetails(name, age, weight) ;
    
    return 0 ;
}
```
Running this code produces the following output:
```
Name  : Dave
Age   : 33
Weight: 167.5
```
But this is horribly specific and requires updating the script every time it gets run.

###Slight improvement###
Okay, lets make the script slightly more generic. Lets say we expect the user to provide 3 parameters on the command line:

1. Person's name
2. Person's age
3. Person's weight

Now the script looks like this:
```cpp
// personaldetails_2.cpp

// compile with:
// g++ -std=c++11 personaldetails_2.cpp -o personaldetails_2
#include <iostream>
#include <string>

void PrintDetails(std::string name, int age, double weight)
{
    std::cout << "Name  : " << name << std::endl;
    std::cout << "Age   : " << age << std::endl;
    std::cout << "Weight: " << weight << std::endl;
    return ;
}

int main (int argc, char** argv)
{
    // Print usage info
    if (argc < 4) {
        std::cout << "\nUSAGE: " << std::string(argv[0]) << " <name> <age> <weight>\n\n";
        return 0 ;
    }
    
    // Define some personal details
    std::string name = std::string(argv[1]) ;
    int age = std::stoi(argv[2]) ;
    double weight = std::stod(argv[3]) ;
    
    // Print the persons details
    PrintDetails(name, age, weight) ;
    
    return 0 ;
}
```
couple of notes:
* Since the user probably doesnt know what the order of parameters are, I included a help message that gets printed by default.
* The `std::stoi()` and `std::stod()` methods are c++11, but since that standard has been around for more than half a decade I dont feel bad for requiring it. 

Now Running this code gives:
```
$ ./personaldetails_2 Dave 33 167.5
Name  : Dave
Age   : 33
Weight: 167.5
```

###Using CLOptions###
Great! But maybe I dont always need the name, or maybe I have a default weight value that I could use when none is available. This is where CLOptions begins to shine! Here is how the same script would be implemented using CLOptions:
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
    options.AddStringParam("Name",
                           "This is the person's name.",
                           "") ;
    options.AddIntParam("Age",
                            "The age of the person in years",
                            0) ;
    options.AddDoubleParam("Weight",
                            "The weight of the person in pounds.",
                            0.0);
    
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
Now, before we look at how this code runs, let's break down what has changed.
####Include Statement####
The first noticeable change is the extra `#include "CLOptions.h"` at the beginning. The reason for this is obvious enough. This allows us to actually include the CLOptions class in our code.

####Defining Command Line Arguments####
The next addition is the code that actually creates the CLOptions object and defines the `Name`, `Age`, and `Weight` parameters.
```cpp
    // Define the command line arguments
    CLOptions options ;
    options.AddStringParam("Name",
                           "This is the person's name.",
                           "") ;
    options.AddIntParam("Age",
                            "The age of the person in years",
                            0) ;
    options.AddDoubleParam("Weight",
                            "The weight of the person in pounds.",
                            0.0);
```
Notice that we're actually defining arguments of different types. `Name` is defined as a `string`, `Age` as an `int` and `Weight` as a `double`. This tells CLOptions what type of variable we can return this as. There is also a `CLOptions::AddBoolParam()` method for defining boolean variables. The arguments to these function calls are all the same:
1. **Argument name:** This is the value that will be passed as `-Argument <value>`
2. **Description:** This is a description of the parameter. This will be printed when the user passes the help option
3. **Default Value:** This is some value that will be used when this parameter is not defined by the user.

This block of code could easily be put into another method to simplify the `main()` function.
####Parsing Command Line###
Once all of the parameters are defined, you need to parse the options passed on the command line. This is done in the following:
```cpp
    // Parse the command line options
    if (options.ParseCommandLine(argc, argv)) {
        return 0 ;
    }
```
The `ParseCommandLine()` method returns true if there is some issue or the user requests the help option. When placed in an `if` statement like this, the script can be exited immediately if one of these happens.

####Using the arguments####
The arguments are accessed in one of two ways:

1. Depending on how the parameter was defined, you can access it by the appropriate `As<Type>()` method. For example, the `Name` parameter was declared using `AddStringParam()` so it is accessed using `AsString()`. The `Age` parameter was declared using `AddIntParam()` so it is accessed using `AsInt()`. Current method for accessing variables
    * Declared as: `AddBoolParam`, Accessed using: `AsBool`
    * Declared as: `AddDoubleParam`, Accessed using: `AsDouble`
    * Declared as: `AddIntParam`, Accessed using: `AsInt`
    * Declared as: `AddStringParam`, Accessed using: `AsString`
2. All arguments can be accessed using the overloaded `operator[]` method which returns the value as a string. So calling `options["Name"]` will return the name as a string, calling `options["Age"]` will return the age as a string, etc...

####Where did the help text go?####
You may have noticed that there is no longer a "Usage" print statement. That's because CLOptions takes care of that for you! If you ran the code with the `-h` or `-help` option, this is what you would get:
```
$ ./personaldetails_3 -h

USAGE: ./personaldetails_3 [options]

AVAILABLE OPTIONS:
  -h, -help [no argument]
               Prints out this help information. 
  -Weight [double, default=0.000000]
               The weight of the person in pounds. 
  -Age [int, default=0]
               The age of the person in years 
  -Name [string, default=]
               This is the person's name. 

```
So now you already have the help option defined. Not only that, but all of the information we provided, including variable names, what type they are, what their default values are, and a description of the parameter is generated for your script!

####Running the script####
Now when we run the script, we can do it in the following way:
```
$ ./personaldetails_3 -Name Dave -Age 33 -Weight 167.5
Name  : Dave
Age   : 33
Weight: 167.5
$ ./personaldetails_3 -Name Sally -Age 29 -Weight 146.7
Name  : Sally
Age   : 29
Weight: 146.7
```
So the code has now become much more flexible and hopefully more useful to the user.

Hopefully you found this basic tutorial useful. You can find the scripts included here under the `tutorial/` directory. In later sections you'll see how you can add a parameter that will allow you to pass arguments from a text file and how to add version information to your script.