In `EasyCL` library all abstractions are made maximum independent from each other. This achieved by using the container `std::map`.

### How does it works?
Let's suppose we have some object **A** which state depends of some state of object **B** in moment. Wherein any copy of **A** just are mapping the states of this object depending on different **B** objects.
We want to make object **A** being in multiple states in a moment depending on states of multiple **B** objects.
Otherwise, we want to make **A** state to abstract.

Why do we need it? In this case each copy of **A**  represents the same object just in different situations. Then it is more convenient to control single object instead a lot of its copies.

For example, we have one buffer on host memory and a lot of its buffers-copies on devices. All this buffers are representing the same buffer on host, but we have to manipulate them as independent objects. We want to have only one buffer on host that abstract all its copies on devices and we can manipulate them all through it.

How to solve this problem? One way is to create some map of **A** state's depending on states of several **B** objects. Best solution to implement this -  use `std::map` container. Next we can encapsulate this map by object **aA**:
```c++
class aA{
std::map<B, A> a;
...
}
```

In `EasyCL` library these classes are using principle above:
- Program. Program independence from device context `std::map<cl_context, cl_program>`
- Kernel. Kernel independence from the program `std::map<cl_program, cl_kernel>`
- Buffer. Buffer independence of device context `std::map<cl_context, cl_mem>`