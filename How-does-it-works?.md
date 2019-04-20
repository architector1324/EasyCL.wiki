In the library `EasyCL` all abstractions are made in such a way as to be as independent from each other. This is achieved by using the container `std::map`.

How it works? Imagine that there is some resource **A**, which depends on resource **B**. Then, in order to make an independent abstraction, it is enough to make a map in which the state (or resources) of a given object will correspond to all the objects B:
```c++
auto abstract_A_from_B = std::map<A, B>();
``` 

According to this principle, the following library classes are built:
- Program. Program independence from device context `std::map<cl_context, cl_program>`
- Kernel. Kernel independence from the program `std::map<cl_program, cl_kernel>`
- Buffer. Buffer independence of device context `std::map<cl_context, cl_mem>`