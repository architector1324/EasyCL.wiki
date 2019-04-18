This is an abstraction of the program from the devices of the final execution. Once created, the program can be used on various devices.

### Constructors
```c++
ecl::Program(const char* src);
ecl::Program(const std::string& src);
```

**Example**:
```c++
ecl::Program myProg = "__kernel void name_of_my_kernel(){...}";
```

### Static
Also you can load source program from file:
```c++
static std::string load(const std::string& filename);
```

**Example**:
```c++
auto prog = ecl::Program::load("program.cl");
```

`program.cl`:
```c
void __kernel name_of_my_kernel(){ }
```

### Getters / setters
To get / set source:
```c++
const std::string& getSource() const;
void setSource(const std::string& src);
```

### Operators
You can use overloaded operators:
1. Equality:
```c++
myProg = const char*;
myProg = const std::string&;

myProg += const char*;
myProg += const std::string&;
myProg += const std::Program&;
```

2. Friend:
```c++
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

### Copy / move
Also you can use (copy / move) (constructors / operator=)!
1. Copy:
```c++
Program(const Program&);
prog = const Program&;
```

**Example**:
```c++
ecl::Program prog = "test";
ecl::Program prog2 = prog; // copy Program from prog
```

2. Move:
```c++
Program(Program&&);
prog = std::move(Program&&);
```

**Example**:
```c++
ecl::Program prog = "test";
ecl::Program prog2 = std::move(prog); // now prog is clear, prog2 grab Program
```