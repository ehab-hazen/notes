# Examples
### std::ref
Used to create a copyable object that holds a reference to the original value. One of the cases when it is necessary:
```cpp
void worker(int &data) {
	data = 15;
}

int main() {
	int data = 0;
	std::thread t1(worker, data); // compiler error
	std::thread t1(worker, std::ref(data));
	t1.join();
	return 0;
}
```

### std::string_view
1. does not manage its own memory
2. provides read-only access to a sequence of characters
3. we can construct it in following ways:
```cpp
// from string literal
std::string_view sv1{"hello"};

// from std::string
std::string     s = "hello";
std::string_view sv2{s};

// from char* + size
std::string_view sv3{s.data(), s.size()};
const char* cstr = "hello";

// from const char*
std::string_view sv4{cstr};

// from partial view
std::string_view sv5{&s[1], 3}; // "ell"
```

### Lambda
1. capture-by-value variables in a lambda expression are `const`. This is because the `operator()` of a closure class is const and so all captured variables (not parameters) are not modifiable.
2. We can use the `mutable` keyword to change this behaviour
```cpp
int x = 0;
[x]() {
	x = 1; // ❌ compiler error
};
[x]() mutable {
	x = 1; // ✅
};
```

### std::cout
`cout` is thread-safe internally but even still we see the outputs of multiple threads mashed up together in the terminal. This is because `cout` provides thread safety at the character, meaning that multiple threads concurrently writing to `cout` will not cause undefined behaviour. The story is different when strings comprising of multiple characters are used in `cout` or multiple calls made to `operator<<` in a single `cout` statement. For that, you have three choices:
1. If you are using C++20, use `osyncstream`
2. Create a class that handles synchronization, see [this answer](https://stackoverflow.com/a/2196183)
3. Use fully formed strings and a single call to `operator<<`. The Standard does not guarantee thread-safety for this method but in practice it works as expected
### static & inline
`static` makes a variable local to a translation unit (TU), multiple TUs may define a global static variable with the same name without linker error
`inline` ❓

# Insights
1. `std::shared_ptr<T>::use_count()` does not increase when passing by reference
2. ❓ what are int_least and int_fast types