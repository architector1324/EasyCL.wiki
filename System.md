The **EasyCL** library consists of the *ecl* namespace, which contains 9 classes. The most important class `System` contains information about all platforms and is singelton. It wraps the vector of pointers to the objects of the `Platform` class, which will be discussed later.

### Initialization
First of all, this class must be initialized:
```c++
ecl::System::init();
```
*Note*: It is not necessary to do this explicitly. It is automatically initialized at the first attempt to access it. For example, you can get a reference to the first available platform.

### Getters
1. Get platform:
```c++
// ecl::System::init(); 
ecl::System::getPlatform(0); // automaticaly init and get ref to first platform
```

2. Get platforms count:
```c++
std::size_t getPlatformsCount();
```

3. Get platforms vector:
```c++
const std::vector<const Platform*>& getPlatformsVector();
```

### Release
After completing work with the library, it is required to explicitly release the resources of this class:
```c++
ecl::System::release();
``` 

*Note*: After this action, the library can be reused only after reinitialization (explicitly or implicitly) of the `System` class.