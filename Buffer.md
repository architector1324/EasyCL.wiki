The buffer is an abstraction that allows you to manage data between the host and the device. 

### Constructor
```c++
ecl::Buffer(void* ptr, std::size_t size, ecl::ACCESS access); 
```

*Note*: Creating new buffer means create some abstract object. Physically, memory will allocate on device when method `createBuffer` will be called!

**Example**:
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
1. Get / set pointer to host data:
```c++
void* getPtr();
void setPtr(void* data_ptr);
```

*Note*: You can use any host ptr to store data!

2. Get buffer size:
```c++
std::size_t getSize() const;
```

3. Get buffer access type:
```c++
ACCESS getAccess() const;
```

4. Get buffer by context:
```c++
cl_mem getBuffer(cl_context context) const;
```

### Copy / move
Also you can use (copy / move) (constructors / operators=):
1. Copy:
```c++
Buffer(const Buffer&);
buffer = const Buffer&;
```

**Example**:
```c++
int A[] = {1, 2, 3};
auto buf = ecl::Buffer(A, 3 * sizeof(int), ecl::ACCESS::READ_WRITE);
auto buf2 = buf; // same pointer, new buffer
```

2. Move:
```c++
Buffer(Buffer&&);
buffer = std::move(Buffer&&);
```

```c++
int A[] = {1, 2, 3};
auto buf = ecl::Buffer(A, 3 * sizeof(int), ecl::ACCESS::READ_WRITE);
auto buf2 = std::move(buf); // just grabs buffer from `buf`
```

3. View:
```c++
void view(Buffer&);
```

*Note*: Share buffer

### Context
```c++
bool checkBuffer(cl_context context) const; // check if buffer created for current context
void createBuffer(cl_context context); // create buffer for current context (if not created yet)
void releaseBuffer(cl_context context); // clear buffer for current context
```

Totally, `ecl::Buffer` is still a low-level abstraction in *EasyCL API*. There are two different high-level containers that are inherited from `Buffer`:
- [Variable](https://github.com/architector1324/EasyCL/wiki/Variable)
- [Array](https://github.com/architector1324/EasyCL/wiki/Array)