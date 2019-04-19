The `Platform` class is a wrapper over the` cl_platform_id` handler. It consists of the given handler, a string containing the name of the platform, and also of 3 vectors `cl_device_id`. Each vector contains handlers of devices of the same type (cpu, gpu or accelerator).

### Constructor
To create an object of this class, pass the `cl_platform_id` handler to the constructor:
```c++
ecl::Platform(cl_platform_id platform_id);
```

*Note*: The user does not need to do this, since the `System` class does this automatically during initialization!

### Getters
Next you can get any device handler `cl_device_id` of the required type.
1. Get device handler:
```c++
cl_device_id getDevice(std::size_t device_id, ecl::DEVICE device_type) const;
```

*Note*:
```c++
ecl::DEVICE::CPU; // cpu
ecl::DEVICE::GPU; // gpu
ecl::DEVICE::ACCEL; // accelerator
```
2. Get devices count:
```c++
std::size_t getDevicesCount(ecl::DEVICE type) const;
```

3. Get vector to devices:
```c++
const std::vector<cl_device_id>& getDevicesVector(ecl::DEVICE type) const;
```

4.You can also get the name of the platform and put it on stream:
```c++
const std::string& getName() const;
std::ostream& << const ecl::Platform&;
```

5. Last thing you can do with this class is to get the necessary information about the platform or device:
```c++
std::string getPlatformInfo(cl_platform_info) const;
std::string getDeviceInfo(std::size_t device_id, ecl::DEVICE device_type, cl_device_info info) const;
```

*Note*: It is not required to release the resources of the platform manually, since they are automatically released when the platform object destructor is called!