# EasyCL Wiki

## API
### Arguments
Buffer is an abstraction over the kernel arguments. Once created, the buffer can be used in different kernels of OpenCL programs.
#### Buffer
```c++
ecl::Buffer(void* data_ptr, std::size_t data_size, ecl::ACCESS access); 
```

Example:
```c++
int A[] = {1, 2, 3};
auto buf = ecl::Buffer(A, 3 * sizeof(int), ecl::ACCESS::READ_WRITE);
```

Control the context:
```c++
bool checkBuffer(cl_context context) const; // check if buffer created for current context
void createBuffer(cl_context context); // create buffer for current context (if not created yet)
void releaseBuffer(cl_context context); // clear buffer for current context
```

*Note*: Buffer is wrapping `std::map<cl_context, cl_mem>` that allows you to use only one buffer for different `cl_context`. It's a low-level feature, so you don't need to create context manually (see `Computers` chapter)

Getters / setters:
```c++
void* getDataPtr();
std::size_t getDataSize() const;
ACCESS getAccess() const;
cl_mem getBuffer(cl_context context) const;

void setDataPtr(void* data_ptr);
void setDataSize(std::size_t data_size);
void setAccess(ACCESS access);
```

Example:
```c++
int A[] = {1, 2, 3};
int B[] = {4, 5, 6};
auto buf = ecl::Buffer(A, 3 * sizeof(int), ecl::ACCESS::READ_WRITE);

buf.setDataPtr(B);
```

Also you can use (copy / move) (constructors / operators=):
```c++
Buffer(const Buffer&);
buffer = const Buffer&;

Buffer(Buffer&&);
buffer = std::move(Buffer&&);
```

Example:
```c++
int A[] = {1, 2, 3};
auto buf = ecl::Buffer(A, 3 * sizeof(int), ecl::ACCESS::READ_WRITE);
auto buf2 = buf; // now 'buf2' has it's own array

buf2 = std::move(buf); // now 'buf' is clear, 'buf2' owns 'A'
```

*Note*:
```c++
ecl::ACCESS::READ; // read-only data
ecl::ACCESS::WRITE; // write-only data
ecl::ACCESS::READ_WRITE; // default
```

There are another two different types of arguments that are inherited from `Buffer`:
#### Variables
```c++
ecl::Variable<T>();
ecl::Variable<T>(const& T value);
ecl::Variable<T>(ecl::ACCESS);
ecl::Variable<T>(const T& value, ecl::ACCESS);
```

Example:
```c++
ecl::Variable<int> a; // not-initialized
ecl::Variable<int> b = 5; // b = 5
ecl::Variable<float> c(7.0f, ecl::ACCESS::READ); // c = 7.0f (read-only)
```
To get /set value:
```c++
const T& getValue() const;
void setValue(const T& value);
```

Also you can use overloaded operators:
```c++
var++;
var--;
var = const T&;
var += const T&;
var -= const T&;
var *= const T&;
var /= const T&;

Variable<T>& = var + const T&;
Variable<T>& = var - const T&;
Variable<T>& = var * const T&;
Variable<T>& = var / const T&;

operator T&(); // casting-overload
```

Example:
```c++
ecl::Variable<int> a = 3;
ecl::Variable<int> b = 5;

a += 2; // a = 5
a -= b; // a = 0

b.setValue(3); // b = 3
b = 3; // same

b = b * a; // b = 0
```

Example:
```c++
void foo(int a){
    std::cout << a << std::endl; // 5
}

ecl::Variable<int> a = 5;
foo(a);
```

*Note*: So, if any function takes a reference or const reference, or value of `T` you may pass `Variable<T>` instead!


You can use (copy / move) (constructors / operator=):
```c++
// copy
Variable<T>(const Variable<T>&);
var = const Variable<T>&;

// move
Variable<T>(Variable<T>&&);
var = std::move(Variable<T>&&);
```

Example:
```c++
ecl::Variable<int> a;
ecl::Variable<int> b = 5;
ecl::Variable<int> c = b; // copy

a = b; // copy
```

```c++
ecl::Variable<int> a = 2;
ecl::Variable<int> b = std::move(a);
// now 'a' is empty, 'b' grabs all data
ecl::Variable<int> c = 4;

c = std::move(b);
/*
now 'b' is empty
'c' erase itself data and grabs it from 'b'
*/
```

You can use variables with ostreams:
```c++
ostream& << const Variable<T>&;
```

Example:
```c++
ecl::Variable<double> a = 6.0;
std::cout << a; // 6.0
```

*Note*: All these operation done only on host. To know how to work with devices, look at `Computer` section.

#### Arrays
```c++
ecl::Array<T>();
ecl::Array<T>(size_t array_size);
ecl::Array<T>(size_t array_size, ecl::ACCESS);
ecl::Array<T>(const T* array, size_t array_size, ecl::CONTROL);
ecl::Array<T>(T* array, size_t array_size, ecl::ACCESS, ecl::CONTROL);
```

Example:
```c++
ecl::Array<int> a; // not-initialized

// new int[5], it will automatically free
ecl::Array<int> b(5);

int C[4] = {1, 2, 3, 4};
ecl::Array<int> c(C, 4, ecl::CONTROL::FREE);
/*
you have to clear 'C' manually
in this case, it's on stack
so, no problems
*/

// read-only array, it will automatically free
ecl::Array<int> d(new int[6], 6, ecl::ACCESS::READ, ecl::CONTROL::BIND);

// another example
int* E = new int[3];
ecl::Array<int> e(E, 3, ecl::CONTROL::FREE); // you have to clear 'E' manually

delete[] E;
```

*Note*:
```c++
ecl::ACCESS::READ; // read-only for array
ecl::ACCESS::WRITE; // write-only for array
ecl::ACCESS::READ_WRITE; // default
```

```c++
ecl::CONTROL::BIND; // after deleting an object, it frees memory from array pointer
ecl::CONTROL::FREE; // doesn't free array, you have to free it manually
```

To get pointer to array:
```c++
const T* getConstArray() const;
T* getArray();
```

To change pointer to array:
```c++
void setArray(const T* array, size_t array_size);
void setArray(T* array, size_t array_size, ecl::ACCESS);
```

Also you can use overloaded access operator:
```c++
T& array[size_t]
```

Example:
```c++
ecl::Array<float> a(3);

a[0] = 0.0f;
a[1] = 1.0f;
a[2] = -3.4f;
```

You can use (copy / move) (constructors / operator=):
```c++
// copy
Array<T>(const Array<T>&);
arr = const Array<T>&;

// move
Array<T>(Array<T>&&);
arr = std::move(Array<T>&&);
```

Example:
```c++
ecl::Array<int> a;

int B[] = {1, 2, 3, 4, 5};
ecl::Array<int> b(B, 5);

ecl::Array<int> c = b; // copy hole B array

a = b; // copy hole B array
```

```c++
int A[] = {1, 2, 3};
ecl::Array<int> a(A, 3);

ecl::Array<int> b = std::move(a);
// now 'a' is empty, 'b' grabs a pointer to 'A'

ecl::Array<int> c(4);

c = std::move(b);
/*
now 'b' is empty
'c' erase itself data and grabs it from 'b'
*/
```

Also as in **Variables**, you can use overloaded casting:
```c++
operator T*();
```

Example:
```c++
void foo(const int* a){
    std::cout << a[0] << std::endl; // 1
    std::cout << a[1] << std::endl; // 2
    std::cout << a[2] << std::endl; // 3
}

int A[] = {1, 2, 3};
ecl::Array<int> a(A, 3);

foo(a);
```


You can use arrays with ostreams as a pointer:
```c++
ecl::ostream& << const ecl::Array<T>&;
```

Example:
```c++
int A[] = {1, 2, 3};
ecl::Array<double> a(A, 3);

std::cout << A;
std::cout << a; // same address as 'A'
```

*Note*: All these operation done only on host. To know how to work with devices, look at `Computer` section.


### Kernels
This is an abstraction of kernels in the OpenCL program. Once created, the kernel can be used in various programs.
```c++
Kernel(const char* name);
Kernel(const std::string& name);
```

Example:
```c++
ecl::Kernel myKern = "name_of_my_kernel";
```

To get / set kernel name:
```c++
const std::string& getName() const;
void setName(const std::string& name);
```

You can use overloaded operators:
```c++
myKern = const char*;
myKern = const std::string&;

myKern += const char*;
myKern += const std::string&;
myKern += const std::Kernel&;

Kernel kern = myKern + const char*;
Kernel kern = myKern + const std::string&;
Kernel kern = myKern + const std::Kernel&;
```

Example:
```c++
ecl::Kernel kern = "name";
ecl::Kernel temp = "_of_my_";

kern += temp + "kernel"; // name_of_my_kernel
```

Also you can use (copy / move) (constructors / operator=):
```c++
// copy
Kernel(const Kernel&);
kern = const Kernel&;

// move
Kernel(Kernel&&);
kern = std::move(Kernel&&);
```

Example:
```c++
ecl::Kernel kern = "test";
ecl::Kernel kern2 = kern; // copy Kernel from kern
ecl::Kernel temp = "";

temp = std::move(kern); // now kern is clear, temp grab Kernel
```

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

### Computers
This is an abstraction of the execution device, which is a logical execution device. One physical execution device may have several computers.
```c++
ecl::Computer video(size_t device_index, const ecl::Platform* platform, ecl::DEVICE);
```

*Note*:
```c++
ecl::DEVICE::CPU; // CPU
ecl::DEVICE::GPU; // GPU
ecl::DEVICE::ACCEL; // Accelerator
```

Example:
```c++
auto plat = ecl::System::getPlatform(0); // first platform
ecl::Computer video(0, plat, ecl::DEVICE::GPU); // first GPU on this platform
```

Methods:
1. Sending data to Device:
```c++
void send(Buffer& arg);
void send(const std::vector<Buffer*>& args);
```
Also you can use overloaded operator:
```c++
video << Buffer&;
```

2. Receiving data from Device:
```c++
void receive(Buffer& arg);
void receive(const std::vector<Buffer*>& args);
```
```c++
video >> Buffer&;
```

3. Releasing data in Device:
```c++
void release(Buffer& arg);
void release(const std::vector<Buffer*>& args);
```

4. Grabbing data from Device:
```c++
void grab(Buffer& arg);
void grab(const std::vector<Buffer*>& args);
```
*Note*: it's just receives data from device and release it. 

5. Execute program on Device (SIMD):
```c++
void compute(ecl::Program& prog, ecl::Kernel& kern, const std::vector<const Buffer*>& args, const std::vector<size_t>& global_work_size);
void compute(ecl::Program& prog, ecl::Kernel& kern, const std::vector<const Buffer*>& args, const std::vector<size_t>& global_work_size, const std::vector<size_t>& local_work_size);
```

6. Get device name:
```c++
const std::string& getName() const;
```


Also you can get device name with ostreams:
```c++
ecl::ostream& << const ecl::Computer&;
```

Example:
```c++
auto plat = ecl::System::getPlatform(0);
ecl::Computer video(0, p, ecl::DEVICE::GPU);

std::cout << video;
```