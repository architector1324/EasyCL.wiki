### Programs
This is an abstraction of the program from the devices of the final execution. Once created, the program can be used on various devices.
```c++
ecl::Program(const char* src);
ecl::Program(const std::string& src);
```

Example:
```c++
ecl::Program myProg = "__kernel void name_of_my_kernel(){...}";
```
Also you can load source program from file:
```c++
static std::string load(const std::string& filename);
```
To get / set source:
```c++
const std::string& getSource() const;
void setSource(const std::string& src);
```

Operators, copy / move constructors, ostream interaction is the same as in `Kernel`