This is an abstraction of kernels in the OpenCL program. Once created, the kernel can be used in various programs.

### Contructors
```c++
Kernel(const char* name);
Kernel(const std::string& name);
```

**Example**:
```c++
ecl::Kernel myKern = "name_of_my_kernel";
```

### Getters / setters
To get / set kernel name:
```c++
const std::string& getName() const;
void setName(const std::string& name);
```

### Operators
You can use overloaded operators!
1. Equality:
```c++
myKern = const char*;
myKern = const std::string&;

myKern += const char*;
myKern += const std::string&;
myKern += const std::Kernel&;
```

2. Friend:
```c++
Kernel kern = myKern + const char*;
Kernel kern = myKern + const std::string&;
Kernel kern = myKern + const std::Kernel&;
```

**Example**:
```c++
ecl::Kernel kern = "name";
ecl::Kernel temp = "_of_my_";

kern += temp + "kernel"; // name_of_my_kernel
```

### Copy / move
Also you can use (copy / move) (constructors / operator=)!
1. Copy:
```c++
Kernel(const Kernel&);
kern = const Kernel&;
```
**Example**:
```c++
ecl::Kernel kern = "test";
ecl::Kernel kern2 = kern; // copy Kernel from kern
```

2. Move:
```c++
Kernel(Kernel&&);
kern = std::move(Kernel&&);
```

**Example**:
```c++
ecl::Kernel kern = "test";
ecl::Kernel kern2 = std::move(kern); // now kern is clear, kern2 grab Kernel
```

