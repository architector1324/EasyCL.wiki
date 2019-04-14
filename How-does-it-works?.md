## System
Библиотека **EasyCL** состоит из пространства имен *ecl*, которое содержит 9 классов. Самый главный класс `System` содержит информацию обо всех платформах и является сингельтоном. Он оборачивает вектор указателей на обьекты класса `Platform`, который будет рассмотрен далее.

В первую очередь, этот класс должен быть проинициализирован:
```c++
ecl::System::init();
```
Необязательно делать это явно. Он автоматически проинициализируется при первой попытке к нему обратится. Например, можно получить ссылку на первую доступную платформу:
```c++
// ecl::System::init(); 
ecl::System::getPlatform(0); // automaticaly init and get ref to first platform
```
После завершения работы с библиотекой требуется явно релизнуть ресурсы данного класса:
```c++
ecl::System::release();
``` 

*Note*: После данного действия переиспользовать библиотеку можно только после переинициализации (явно или неявно) класса `System`

**PROGRAM**
```c++
#include "EasyCL.hpp"

int main(){
    ecl::System::init(0);
    return 0;
}
```

## Platform
Класс `Platform` является обреткой над хендлером `cl_platform_id`. Он состоит из данного хендлера, строки, содержащую имя платформы, а также из 3х векторов `cl_device_id`. Каждый вектор содержит в себе устройства одного типа (cpu, gpu или accelerator).
Чтобы создать обьект данного класса, следует передать хендлер `cl_platform_id` в конструктор:
```c++
ecl::Platform(cl_platform_id platform_id);
```

*Note*: Пользователю делать этого не требуется, так как класс `System` делает это автоматически при инициализации!

Далее вы можете получить любой хендлер устройства `cl_device_id` требуемого типа:
```c++
cl_device_id getDevice(std::size_t device_id, ecl::DEVICE device_type) const;
```

*Note*:
```c++
ecl::DEVICE::CPU; // cpu
ecl::DEVICE::GPU; // gpu
ecl::DEVICE::ACCEL; // accelerator
```

Также вы можете получить имя платформы или вывести его в поток:
```c++
const std::string& getName() const;
std::ostream& << const ecl::Platform&;
```

Последнее что вы можете сделать с данным классом, это получить необходимую информацию о платформе или устройстве:
```c++
std::string getPlatformInfo(cl_platform_info) const;
std::string getDeviceInfo(std::size_t device_id, ecl::DEVICE device_type, cl_device_info info) const;
```

*Note*: Освобождать ресурсы платформы в ручную не требуется, так-как они автоматически освобождаются при вызове деструктора обьекта платформы!

**PROGRAM**
```c++
#include "EasyCL.hpp"

int main(){
    auto plat = ecl::System::getPlatform(0);
    return 0;
}
```

## How abstractions work?
В библиотеке `EasyCL` все абстракции сделаны таким образом, чтобы быть максимально независимыми друг от друга. Достигается это за счет использования контейнера `std::map`

Как это работает? Представим, что есть какой-то ресурс A, который зависит от ресурса B. Тогда, чтобы сделать независимую абстракцию, достаточно составить карту, в которой будет приведено соответствие состояния (или ресурсов) данного обьекта от всех встречающихся обьектов B:
```c++
auto abstract_A_from_B = std::map<A, B>();
``` 

По такому принципу построены следующие классы библиотеки:
- Program. Независимость программы от контекста устройства std::map<cl_context, cl_program>
- Kernel. Независимость ядра от программы std::map<cl_program, cl_kernel>
- Buffer. Независимость буфера от контекста устройства std::map<cl_context, cl_mem>

## What next?
### Computer
Окей, я проинициализировал платформы, получил указатель на нужную мне платформу, что дальше?
Дальше вам нужно создать так называемый вычислитель - обьект класса `Computer`. Это абстракция над физическим устройством, по своей сути являющиеся логическим устройством.
```c++
ecl::Computer(std::size_t device_id, const Platform& platform, ecl::DEVICE device_type);
```

```c++
#include "EasyCL.hpp"

int main(){
    auto plat = ecl::System::getPlatform(0);
    auto gpu = ecl::Computer(0, plat, ecl::DEVICE::GPU);
    return 0;
}
```

### Buffer
Дальше вам нужно создать буффер, который позволит управлять данным на хосте и устройстве:
```c++
#include "EasyCL.hpp"

int main(){
    auto plat = ecl::System::getPlatform(0);
    auto gpu = ecl::Computer(0, plat, ecl::DEVICE::GPU);

    int A[] = {1, 2, 3};
    auto a = ecl::Buffer(A, 3 * sizeof(int), ecl::ACCESS::READ_WRITE);

    return 0;
}
```

*Note*: В библиотеке класс `Buffer` является низкоуровневой абстракцией, потому не очень удобна в использовании. От нее унаследованы два более удобных класса, которые детально рассмотрены в API.

### Program