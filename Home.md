# compile-time-expressions-from-strings

Welcome to the compile-time-expressions-from-strings wiki!

# About
This library provides compile-time expression evaluation from strings, with interpolation, and callsite level errors/restraints.

This library is:
- Single header only
- No external dependency
- Lightweight
- Portable
- Tiny (< 400 loc)
- Entirely constexpr
- Free from any namespace/ADL polution
- Free from any preprocessor, codegen, or hacks.
- Free from any nested errors (everything is strictly restraint)

# Example

```cpp
auto constexpr my_function(std::intmax_t, std::string_view, std::intmax_t) { return 1; }
auto constexpr my_variable = 123;

auto constexpr result = cte::expression_evaluation<"-(1 + 2) * 3 / my_function(5, \"test\", my_variable)", my_function, my_variable>;
```

# Motivation

After writing a compile-time json parsing library https://github.com/irvgit/compile-time-json/ I thought it would be nice to be able to evaluate an expression stored within a json value's string, so I wrote this library to be able to do exactly that:

```cpp
auto constexpr hash_fn = [](auto&& char_range, std::intmax_t factor) -> std::intmax_t { return std::ranges::fold_left_first(char_range, [&](auto a, auto b) { return b * factor + a; }).value(); };

auto constexpr data = std::to_array(R"(
{
    "name": "john smith",
    "age": 25,
    "hash": "hash_fn(name, age) * 32"
}
)");

//// or from a file:
// constexpr char data[] = {
//     #embed "file.json"
// };

auto constexpr name     = ctf::read_json<data>.at_key<"name">;
auto constexpr age      = ctf::read_json<data>.at_key<"age">;
auto constexpr hash     = ctf::read_json<data>.at_key<"hash">;
auto constexpr result   = cte::expression_evaluation<hash, name, age, hash_fn>;
auto constexpr expected = hash_fn(name, age) * 32;
static_assert(result == expected);
```

The above (**at compile-time**):
1. reads in a json file.
2. parses/extracts fields from the json data.
3. evaluates an expression stored in a field's string value.

# Documentation
- expression_evaluation_t<s, vs...>
   - Type alias that deduces the expression result type (equivalent to decltype(evaluate_expression<s, vs...>())
- evaluable<s, vs...>
   - Concept that specifies that the expression evaluate_expression<s, vs...>() is well-formed 
- evaluate_expression<s, vs...>
   - Function object that evaluates the expression s interpolating vs...
- expression_evaluation<s, vs...>
   - Value helper that yields the result of evaluate_expression<s, vs...>();
# More
A lot of features are supported, for example:
- C++ operators + - * / % ^, unary/binary, with precedence, (might add the rest of C++ operators).
- Function calls `func(args...)` (might add type construction `type{args...}`, as well as member access).
- Integral and string literals (integrals are `std::intmax_t`, and strings are `std::string_view`, though might change to `std::array<char, n>`, might add char literals, and floating point literals will need to wait until C++ has a constexpr string to float facility.
- Preserved semantics (you can return references, and reference non copyable/movable entities e.g functions).
- Usage of and string interpolation for functions, callables (including lambda templates) and any other statically stored constexpr object passed.
- Interoperability with custom types, any values of custom types returned from functions can be used throughout the expression.

Example of templated callables:
- Below shows using a templated lambda in an expression
```cpp
auto constexpr fn = [](auto&&... args) { return std::tuple{args...}; };
auto constexpr result = cte::evaluate_expression<"fn(1, fn(2, 3, 4, fn(5, 6, 7, 8)))", fn>();
```

Example of in-place result copy elision:
- Below shows the returning of a non copyable/movable type
```cpp
struct non_copyable_or_movable_type {
    non_copyable_or_movable_type() = default;
    non_copyable_or_movable_type(const non_copyable_or_movable_type&) = delete;
    non_copyable_or_movable_type(non_copyable_or_movable_type&&)      = delete;
};

auto constexpr function() { return non_copyable_or_movable_type{}; }
auto constexpr result = cte::evaluate_expression<"function()", function>();
```

Example of preserved value types/semantics:
- Below shows the returning of a function reference (reference to a non-object)
```cpp
auto constexpr other_function() {}
auto constexpr function() -> auto&& { return other_function; }
auto constexpr && result = cte::evaluate_expression<"function()", function>();
```