This container is a buffer abstraction represents an array of variables or class objects.

### Constructors
1. Uninitialized array:
```c++
ecl::array<T>();
```

**Example**:
```c++
ecl::array<int> a; // not-initialized
```

2. Array from size and access:
```c++
ecl::array<T>(size_t array_size, ecl::ACCESS access = READ_WRITE);
```

**Example**:
```c++
// new int[5], it will automatically free
ecl::array<int> b(5);
```

3. Array from const pointer:
```c++
ecl::array<T>(const T* array, size_t array_size, ecl::FREE manage = MANUALLY);
```

*Note*:
```c++
ecl::FREE::AUTO; // after deleting an object, it frees memory from array pointer
ecl::FREE::MANUALLY; // doesn't free array, you have to free it manually
```

**Example**:
```c++
/*
you have to clear 'C' manually
in this case, it's on stack
so, no problems
*/
int C[4] = {1, 2, 3, 4};
ecl::array<int> c(C, 4, ecl::FREE::MANUALLY);
```

4. Array from pointer:
```c++
ecl::array<T>(T* array, size_t array_size, ecl::ACCESS, ecl::FREE manage = MANUALLY);
```

**Example**:
```c++
// read-only array, it will automatically free
ecl::array<int> d(new int[6], 6, ecl::ACCESS::READ, ecl::FREE::AUTO);

// another **Example**
int* E = new int[3];
ecl::array<int> e(E, 3, ecl::FREE::MANUALLY); // you have to clear 'E' manually

delete[] E;
```

### Getters
1. Get pointer to array:
```c++
const T* getConstArray() const;
T* getArray();
```

2. Get array size:
```c++
std::size_t getArraySize() const;
```

### Operators
Also you can use overloaded access operator:
```c++
T& array[size_t]
```

**Example**:
```c++
ecl::array<float> a(3);

a[0] = 0.0f;
a[1] = 1.0f;
a[2] = -3.4f;
```

Also as in **Variables**, you can use overloaded casting:
```c++
operator T*();
```

**Example**:
```c++
void foo(const int* a){
    std::cout << a[0] << std::endl; // 1
    std::cout << a[1] << std::endl; // 2
    std::cout << a[2] << std::endl; // 3
}

int A[] = {1, 2, 3};
ecl::array<int> a(A, 3);

foo(a);
```

You can use arrays with ostreams as a pointer:
```c++
ecl::ostream& << const ecl::array<T>&;
```

**Example**:
```c++
int A[] = {1, 2, 3};
ecl::array<double> a(A, 3);

std::cout << A;
std::cout << a; // same address as 'A'
```

### Copy / move
You can use (copy / move) (constructors / operator=)!
```c++
// copy
array<T>(const array<T>&);
arr = const array<T>&;

// move
array<T>(array<T>&&);
arr = std::move(array<T>&&);
```

**Example**:
```c++
ecl::array<int> a;

int B[] = {1, 2, 3, 4, 5};
ecl::array<int> b(B, 5);

ecl::array<int> c = b; // copy hole B array

a = b; // copy hole B array
```

```c++
int A[] = {1, 2, 3};
ecl::array<int> a(A, 3);

ecl::array<int> b = std::move(a);
// now 'a' is empty, 'b' grabs a pointer to 'A'

ecl::array<int> c(4);

c = std::move(b);
/*
now 'b' is empty
'c' erase itself data and grabs it from 'b'
*/
```

*Note*: All these operation done only on host. To know how to work with devices, look at `Computer` section.