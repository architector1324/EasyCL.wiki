The buffer is an abstraction that allows you to manage data between the host and the device.

### Constructor
```c++
ecl::Buffer(void* ptr, std::size_t size, ecl::ACCESS access); 
```

Example:
```c++
int A[] = {1, 2, 3};
auto buf = ecl::Buffer(A, 3 * sizeof(int), ecl::ACCESS::READ_WRITE);
```

*Note*:
```c++
ecl::ACCESS::READ; // read-only data
ecl::ACCESS::WRITE; // write-only data
ecl::ACCESS::READ_WRITE; // default
```

### Getters / setters:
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

### Copy / move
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

### Context
```c++
bool checkBuffer(cl_context context) const; // check if buffer created for current context
void createBuffer(cl_context context); // create buffer for current context (if not created yet)
void releaseBuffer(cl_context context); // clear buffer for current context
```

Totally, `ecl::Buffer` is still a low-level abstraction in *EasyCL API*. There are another two different high-level types of arguments that are inherited from `Buffer`:
- [Variable](https://github.com/architector1324/EasyCL/wiki/Variable)
- [Array](https://github.com/architector1324/EasyCL/wiki/Array)