In `EasyCL` library all abstractions are made maximum independent from each other. This achieved by using the container `std::map`.

### How does it works?
Let's suppose we have some object **A** which state depends of some state of object **B** in moment. Wherein any copy of **A** just are mapping the states of this object depending on different **B** objects.
We want to make object **A** being in multiple states in a moment depending on states of multiple **B** objects.
Otherwise, we want to make **A** state to abstract.

Зачем это нужно? В данном случае, каждая копия объекта **A** являются по сути тем же объектом, просто в другой ситуации. Тогда было бы проще управлять единственным объектом **A**, нежели каждой его копией по отдельности.

Например, у нас есть буфер в памяти на хосте и несколько буферов его копий на устройствах. Все эти копии отображают один и тот-же буфер, однако нам приходится обращаться с ними, как с самостоятельными объектами. Нам хотелось бы иметь единственный буфер на хосте, который бы абстрагировал все буферы на всех устройствах для работы с ними как с одним объектом.

Как же решить данную проблему? Один из путей заключается в создании карты состояний **A** в зависимости от состояний нескольких **B**. Далее эту карту инкапсулирует абстрактный объект **aA**:
```c++
class aA{
std::map<B, A> a;
...
}
```

These classes of `EasyCL` library are built according to this principle:
- Program. Program independence from device context `std::map<cl_context, cl_program>`
- Kernel. Kernel independence from the program `std::map<cl_program, cl_kernel>`
- Buffer. Buffer independence of device context `std::map<cl_context, cl_mem>`