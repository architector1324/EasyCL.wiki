This buffer abstraction represents an array of variables or class objects.
```c++
ecl::Array<T>();
ecl::Array<T>(size_t array_size);
ecl::Array<T>(size_t array_size, ecl::ACCESS);
ecl::Array<T>(const T* array, size_t array_size, ecl::FREE);
ecl::Array<T>(T* array, size_t array_size, ecl::ACCESS, ecl::FREE);
```

Example:
```c++
ecl::Array<int> a; // not-initialized

// new int[5], it will automatically free
ecl::Array<int> b(5);

int C[4] = {1, 2, 3, 4};
ecl::Array<int> c(C, 4, ecl::FREE::MANUALLY);
/*
you have to clear 'C' manually
in this case, it's on stack
so, no problems
*/

// read-only array, it will automatically free
ecl::Array<int> d(new int[6], 6, ecl::ACCESS::READ, ecl::FREE::AUTO);

// another example
int* E = new int[3];
ecl::Array<int> e(E, 3, ecl::FREE::MANUALLY); // you have to clear 'E' manually

delete[] E;
```

*Note*:
```c++
ecl::ACCESS::READ; // read-only for array
ecl::ACCESS::WRITE; // write-only for array
ecl::ACCESS::READ_WRITE; // default
```

```c++
ecl::FREE::AUTO; // after deleting an object, it frees memory from array pointer
ecl::FREE::MANUALLY; // doesn't free array, you have to free it manually
```

To get pointer to array:
```c++
const T* getConstArray() const;
std::size_t getSize() const;
T* getArray();
```

To change pointer to array:
```c++
void setArray(const T* array, size_t array_size);
void setArray(T* array, size_t array_size, ecl::ACCESS);
```

Also you can use overloaded access operator:
```c++
T& array[size_t]
```

Example:
```c++
ecl::Array<float> a(3);

a[0] = 0.0f;
a[1] = 1.0f;
a[2] = -3.4f;
```

You can use (copy / move) (constructors / operator=):
```c++
// copy
Array<T>(const Array<T>&);
arr = const Array<T>&;

// move
Array<T>(Array<T>&&);
arr = std::move(Array<T>&&);
```

Example:
```c++
ecl::Array<int> a;

int B[] = {1, 2, 3, 4, 5};
ecl::Array<int> b(B, 5);

ecl::Array<int> c = b; // copy hole B array

a = b; // copy hole B array
```

```c++
int A[] = {1, 2, 3};
ecl::Array<int> a(A, 3);

ecl::Array<int> b = std::move(a);
// now 'a' is empty, 'b' grabs a pointer to 'A'

ecl::Array<int> c(4);

c = std::move(b);
/*
now 'b' is empty
'c' erase itself data and grabs it from 'b'
*/
```

Also as in **Variables**, you can use overloaded casting:
```c++
operator T*();
```

Example:
```c++
void foo(const int* a){
    std::cout << a[0] << std::endl; // 1
    std::cout << a[1] << std::endl; // 2
    std::cout << a[2] << std::endl; // 3
}

int A[] = {1, 2, 3};
ecl::Array<int> a(A, 3);

foo(a);
```


You can use arrays with ostreams as a pointer:
```c++
ecl::ostream& << const ecl::Array<T>&;
```

Example:
```c++
int A[] = {1, 2, 3};
ecl::Array<double> a(A, 3);

std::cout << A;
std::cout << a; // same address as 'A'
```

*Note*: All these operation done only on host. To know how to work with devices, look at `Computer` section.