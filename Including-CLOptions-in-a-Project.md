In order to use [CLOptions](https://github.com/Jvinniec/CLOptions) in your project just follow these simple steps:

1. **Get the code:** Copy the [CLOptions.h](https://github.com/Jvinniec/CLOptions/blob/master/include/CLOptions.h) file to your local machine. You can do this by either downloading only the file, or by cloning the repository.

2. **Include it in your project:** Include the header file in your project by adding the following line to the top of your script:  
```cpp 
  #include "CLOptions.h"
````

3. **Compile your code:** Note that the CLOptions.h header is c++11, so you need to make sure to add the appropriate flags at compile time. You also need to ensure to add `-I/path/to/cloptionsheader/directory` so that the compiler knows where to find "CLOptions.h". Now, if I wanted to compile the [planetdensity.cpp](https://github.com/Jvinniec/CLOptions/blob/master/examples/planetdensity.cpp) example script I would do the following:
```
g++ -std=c++11 -I/path/to/CLOptions/include planetdensity.cpp -o planetdensity
```

Back to [[Tutorial]]