This is an abstraction of the execution device, which is a logical execution device. One physical execution device may have several computers.

### Constructor
```c++
ecl::Computer video(size_t device_index, const ecl::Platform& platform, ecl::DEVICE);
```

*Note*:
```c++
ecl::DEVICE::CPU; // CPU
ecl::DEVICE::GPU; // GPU
ecl::DEVICE::ACCEL; // Accelerator
```

**Example**:
```c++
auto plat = ecl::System::getPlatform(0); // first platform
ecl::Computer video(0, plat, ecl::DEVICE::GPU); // first GPU on this platform
```

### Getters
Get device name:
```c++
const std::string& getName() const;
```

### Data control
1. Sending data to Device:
```c++
void send(Buffer& arg, ecl::EXEC sync = SYNC);
void send(const std::vector<Buffer*>& args, ecl::EXEC sync = SYNC);
```

*Note*:
```c++
ecl::EXEC::SYNC; // execute and wait on host
ecl::EXEC::ASYNC; // execute async
```

Also you can use overloaded operator:
```c++
video << Buffer&;
```

2. Receiving data from Device:
```c++
void receive(Buffer& arg, ecl::EXEC sync = SYNC);
void receive(const std::vector<Buffer*>& args, ecl::EXEC sync = SYNC);
```
```c++
video >> Buffer&;
```

3. Releasing data in Device:
```c++
void release(Buffer& arg, ecl::EXEC sync = SYNC);
void release(const std::vector<Buffer*>& args, ecl::EXEC sync = SYNC);
```

4. Grabbing data from Device:
```c++
void grab(Buffer& arg, ecl::EXEC sync = SYNC);
void grab(const std::vector<Buffer*>& args, ecl::EXEC sync = SYNC);
```
*Note*: it's just receives data from device and release it. 

### Execution
Compute Frame Struct:
```c++
struct ecl::Frame{
    ecl::Program& prog;
    ecl::Kernel& kern;
    const std::vector<const Buffer*> args;
};
```

1. Execute program on Device (SIMD):
```c++
void grid(const ecl::Frame& frame, const std::vector<size_t>& global_work_size, ecl::EXEC sync = SYNC);
void grid(const ecl::Frame& frame, const std::vector<size_t>& global_work_size, const std::vector<size_t>& local_work_size, ecl::EXEC sync = SYNC);
```

2. Execute program on Device (Task):
```c++
void task(const ecl::Frame& frame, ecl::EXEC sync = SYNC);
```

3. Wait on host:
```c++
void await();
```

### Operators
1. Also you can get device name with ostreams:
```c++
ecl::ostream& << const ecl::Computer&;
```

**Example**:
```c++
auto plat = ecl::System::getPlatform(0);
ecl::Computer video(0, p, ecl::DEVICE::GPU);

std::cout << video;
```

2. Casting:
```c++
operator cl_device_id();
```

### Move
```c++
Computer(ecl::Computer&&);
video = std::move(ecl::Computer&&);
```