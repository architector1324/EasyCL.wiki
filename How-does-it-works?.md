In `EasyCL` library all abstractions are made in such a way as to be as independent from each other. This is achieved by using the container `std::map`.

How does it works? Imagine that there are some resource **A**, which depends on resource **B**. To make **A** independent from **B** you can create some map of all states of **A** accoding to states of **B**:
```c++
auto abstract_A_from_B = std::map<B, A>();
``` 

According to this principle, the following library classes are built:
- Program. Program independence from device context `std::map<cl_context, cl_program>`
- Kernel. Kernel independence from the program `std::map<cl_program, cl_kernel>`
- Buffer. Buffer independence of device context `std::map<cl_context, cl_mem>`