### cmake on s390x

I've installed 3.4.3   
First get the latest stable version here: `[https://cmake.org/download/](https://cmake.org/download/)`  
Then execute the folling:   
`$ tar -xvf cmake-3.4.3.tar  `  
`$ cd cmake-3.4.3  `  
`$ ./bootstrap  `  
`$ make  `  
`$ make install `   


Then check the install directory `/usr/local/bin/cmake --version`  
And check `cmake --version` if they are not the same you must adjust CMAKE_ROOT  
