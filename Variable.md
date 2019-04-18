This container is a buffer abstraction represents a regular variable or class object.

### Constructors
```c++
ecl::var<T>();
ecl::var<T>(const& T value);
ecl::var<T>(ecl::ACCESS);
ecl::var<T>(const T& value, ecl::ACCESS);
```

**Example**:
```c++
ecl::var<int> a; // not-initialized
ecl::var<int> b = 5; // b = 5
ecl::var<float> c(7.0f, ecl::ACCESS::READ); // c = 7.0f (read-only)
```

### Getters / setters
To get /set value:
```c++
const T& getValue() const;
void setValue(const T& value);
```

### Operators
Also you can use overloaded operators!

1. Increment / dicrement:
```c++
var++;
var--;
```

**Example**:
```c++
ecl::var<int> a = 3;
a++; // 4
a--; // 3
```

2. Equality:
```c++
var = const T&;
var += const T&;
var -= const T&;
var *= const T&;
var /= const T&;
```

**Example**:
```c++
ecl::var<int> a = 3;
ecl::var<int> b = 5;

a += 2; // a = 5
a -= b; // a = 0

b = 3;
```

3. Friend:
```c++
var<T>& = var + const T&;
var<T>& = var - const T&;
var<T>& = var * const T&;
var<T>& = var / const T&;
```
**Example**:
```c++
ecl::var<int> a = 3;
ecl::var<int> b = 5;

b = a * 3; // b = 9
```

4. Casting:
```c++
operator T&();
```
*Note*: So, if any function takes a reference or const reference, or value of `T` you may pass `var<T>` instead!

**Example**:
```c++
void foo(int a){
    std::cout << a << std::endl; // 5
}

ecl::var<int> a = 5;
foo(a);
```

5. Out to stream:
```c++
ostream& << const var<T>&;
```

**Example**:
```c++
ecl::var<double> a = 6.0;
std::cout << a; // 6.0
```

### Copy / move
You can use (copy / move) (constructors / operator=):
1. Copy:
```c++
var<T>(const var<T>&);
var = const var<T>&;
```

**Example**:
```c++
ecl::var<int> a;
ecl::var<int> b = 5;
ecl::var<int> c = b; // copy (create buffer and copy value on host)

a = b; // copy
```

2. Move:
```c++
var<T>(var<T>&&);
var = std::move(var<T>&&);
```

**Example**:
```c++
ecl::var<int> a = 2;
ecl::var<int> b = std::move(a); // now 'a' is empty, 'b' grabs all data

ecl::var<int> c = 4;
c = std::move(b); // now 'b' is empty, 'c' grabs all data
```

*Note*: All these operation done only on host. To know how to work with devices, look at `Computer` section.