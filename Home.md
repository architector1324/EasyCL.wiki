# EasyCL Wiki
## How does it works?
To avoid **OpenCL** hardbinding, each abstraction use `std::map` with some of OpenCL handler
Buffer: `std::map<cl_context, cl_mem>`

Program: `std::map<cl_context, cl_program>`

Kernel: `std::map<cl_program, cl_kernel>`

Computer:
- `cl_device`
- `cl_context`
- `cl_command_queue`