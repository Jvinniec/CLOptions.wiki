This section covers how to print out help information for the user. As mentioned in the previous section this functionality is generated for you with out the need for you to provide any additional information beyond defining the parameters. I wont go into a lot of details here, since this topic is fairly straight forward.

## Printing Help Info ##
Using the "CLOptions implementation" example from the [[Defining Command Line Arguments]] tutorial, lets assume we've defined some command line arguments in the following way:
```cpp
// Code sample from tutorial/personaldetails_3.cpp
CLOptions options ;
options.AddStringParam("Name","This is the person's name.","") ;
options.AddIntParam("Age","The age of the person in years",0) ;
options.AddDoubleParam("Weight","The weight of the person in pounds.",0.0);
```
Now, the someone else who is using our script may not know anything about what parameters our script takes, or what the argument names are. If we've compiled our script to have the name `personaldetails_3` the user can easily find out this information by providing our script with the `-h` or `-help` argument:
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

## What Gets Printed ##
Lets break down what was just printed. The first thing that gets printed is the basic usage information
```
USAGE: ./personaldetails_3 [options]
```
This tells our user how to run the script. In theory they already know this information, otherwise they wouldnt be able to print the help text to begin with.

Next, a printout of each command line argument is printed. The order of the help information is as follows:

1. Help option information
2. List of all defined `bool` parameters
3. List of all defined `double` parameters
4. List of all defined `int` parameters
5. List of all defined `string` parameters

Each parameter's information takes the following form:
```
  -<argument name> [<type>, default=<default value provided in definition>]
               <description provided in definition>
```

## How to Control What Gets Printed ##
You can control the information, including the parameter description, by providing different information when defining the parameters. You can also control the amount of indentation and max characters per line for the description by editing the following lines in the `CLOptions.h` file:
```cpp
// Some defines when printing parameter descriptions                                     
#define max_description_width 80    // Controls the maximum # of characters to print in description                                                                              
#define pad_description_width 15    // Controls how many spaces are printed before each line of the description 
```

Back to [[Tutorial]]