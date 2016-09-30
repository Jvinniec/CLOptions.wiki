In order to be as flexible as possible with adding new parameters, CLOptions stores its parameters in a `std::map` object. When the user queries for the variable (either using the overloaded `[]` operator or one of the various `.As<type>()` methods) the map has to search for the correct entry. If trying to access the value stored inside a for-loop like this:
```cpp
for (int i=0; i<1e6; i++) {
   // Calculate some value from the argument 'MyParameter'
   double value = options.AsDouble["MyParameter"] * i ;
   // Do something with 'value'
   /* ... */
}
```
this could cause an undesired amount of overhead as the search for the parameter has to be done in each iteration of the loop.

##Make a copy beforehand##
One way around this overhead is to make a copy of the object before the loop:
```cpp
double myparam = options.AsDouble["MyParameter"] ;
for (int i=0; i<1e6; i++) {
   // Calculate some value from the argument 'MyParameter'
   double value = myparam * i ;
   // Do something with 'value'
   /* ... */
}
```
Now, the search is done only once and we've dramatically reduced the amount of overhead in the computation. 