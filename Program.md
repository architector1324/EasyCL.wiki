This is an abstraction of the program from the devices of the final execution. Once created, the program can be used on various devices.
```c++
ecl::Program(const char* src);
ecl::Program(const std::string& src);
```

**Example**:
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
You can use overloaded operators:
```c++
myProg = const char*;
myProg = const std::string&;

myProg += const char*;
myProg += const std::string&;
myProg += const std::Program&;

Program prog = myProg + const char*;
Program prog = myProg + const std::string&;
Program prog = myProg + const std::Program&;
```

**Example**:
```c++
ecl::Program prog = "my";
ecl::Program temp = "_best_";

prog += temp + "program"; // my_best_program
```

Also you can use (copy / move) (constructors / operator=):
```c++
// copy
Program(const Program&);
prog = const Program&;

// move
Program(Program&&);
prog = std::move(Program&&);
```

**Example**:
```c++
ecl::Program prog = "test";
ecl::Program prog2 = prog; // copy Program from prog
ecl::Program temp = "";

temp = std::move(prog); // now prog is clear, temp grab Program
```