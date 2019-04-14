Класс `Platform` является обреткой над хендлером `cl_platform_id`. Он состоит из данного хендлера, строки, содержащую имя платформы, а также из 3х векторов `cl_device_id`. Каждый вектор содержит в себе хендлеры устройств одного типа (cpu, gpu или accelerator).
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