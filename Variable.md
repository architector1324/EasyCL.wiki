This buffer abstraction represents a regular var or class object.
```c++
ecl::var<T>();
ecl::var<T>(const& T value);
ecl::var<T>(ecl::ACCESS);
ecl::var<T>(const T& value, ecl::ACCESS);
```

Example:
```c++
ecl::var<int> a; // not-initialized
ecl::var<int> b = 5; // b = 5
ecl::var<float> c(7.0f, ecl::ACCESS::READ); // c = 7.0f (read-only)
```
To get /set value:
```c++
const T& getValue() const;
void setValue(const T& value);
```

Also you can use overloaded operators:
```c++
var++;
var--;
var = const T&;
var += const T&;
var -= const T&;
var *= const T&;
var /= const T&;

var<T>& = var + const T&;
var<T>& = var - const T&;
var<T>& = var * const T&;
var<T>& = var / const T&;

operator T&(); // casting-overload
```

Example:
```c++
ecl::var<int> a = 3;
ecl::var<int> b = 5;

a += 2; // a = 5
a -= b; // a = 0

b.setValue(3); // b = 3
b = 3; // same

b = b * a; // b = 0
```

Example:
```c++
void foo(int a){
    std::cout << a << std::endl; // 5
}

ecl::var<int> a = 5;
foo(a);
```

*Note*: So, if any function takes a reference or const reference, or value of `T` you may pass `var<T>` instead!


You can use (copy / move) (constructors / operator=):
```c++
// copy
var<T>(const var<T>&);
var = const var<T>&;

// move
var<T>(var<T>&&);
var = std::move(var<T>&&);
```

Example:
```c++
ecl::var<int> a;
ecl::var<int> b = 5;
ecl::var<int> c = b; // copy

a = b; // copy
```

```c++
ecl::var<int> a = 2;
ecl::var<int> b = std::move(a);
// now 'a' is empty, 'b' grabs all data
ecl::var<int> c = 4;

c = std::move(b);
/*
now 'b' is empty
'c' erase itself data and grabs it from 'b'
*/
```

You can use vars with ostreams:
```c++
ostream& << const var<T>&;
```

Example:
```c++
ecl::var<double> a = 6.0;
std::cout << a; // 6.0
```

*Note*: All these operation done only on host. To know how to work with devices, look at `Computer` section.