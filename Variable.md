This buffer abstraction represents a regular variable or class object.
```c++
ecl::Variable<T>();
ecl::Variable<T>(const& T value);
ecl::Variable<T>(ecl::ACCESS);
ecl::Variable<T>(const T& value, ecl::ACCESS);
```

Example:
```c++
ecl::Variable<int> a; // not-initialized
ecl::Variable<int> b = 5; // b = 5
ecl::Variable<float> c(7.0f, ecl::ACCESS::READ); // c = 7.0f (read-only)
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

Variable<T>& = var + const T&;
Variable<T>& = var - const T&;
Variable<T>& = var * const T&;
Variable<T>& = var / const T&;

operator T&(); // casting-overload
```

Example:
```c++
ecl::Variable<int> a = 3;
ecl::Variable<int> b = 5;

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

ecl::Variable<int> a = 5;
foo(a);
```

*Note*: So, if any function takes a reference or const reference, or value of `T` you may pass `Variable<T>` instead!


You can use (copy / move) (constructors / operator=):
```c++
// copy
Variable<T>(const Variable<T>&);
var = const Variable<T>&;

// move
Variable<T>(Variable<T>&&);
var = std::move(Variable<T>&&);
```

Example:
```c++
ecl::Variable<int> a;
ecl::Variable<int> b = 5;
ecl::Variable<int> c = b; // copy

a = b; // copy
```

```c++
ecl::Variable<int> a = 2;
ecl::Variable<int> b = std::move(a);
// now 'a' is empty, 'b' grabs all data
ecl::Variable<int> c = 4;

c = std::move(b);
/*
now 'b' is empty
'c' erase itself data and grabs it from 'b'
*/
```

You can use variables with ostreams:
```c++
ostream& << const Variable<T>&;
```

Example:
```c++
ecl::Variable<double> a = 6.0;
std::cout << a; // 6.0
```

*Note*: All these operation done only on host. To know how to work with devices, look at `Computer` section.