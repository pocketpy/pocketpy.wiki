This report summarizes my work during GSoC 2024.

# About me

I'm a sophomore at Tongji University. My main interests are in programming language(especially C++ and Python), compilers and system. I am working on pocketpy and clang now. My pensonal blog is www.ykiko.me.

# Overview

pocketpy is a lightweight Python interpreter written in pure C11. It is designed to be as lightweight as possible and easily embedded in other applications. It provides low-level APIs for interacting with the interpreter. However, using these APIs directly to write bindings for C++ code is challenging, similar to the issues faced by CPython. pybind11, a popular library, offers a simple and user-friendly interface for creating Python bindings for C++ code, but it is primarily designed for CPython and PyPy. To simplify the process of writing bindings for C++ code and to facilitate code migration from CPython to pocketpy, we decided to provide a pybind11-compatible interface.

To achieve this goal, we have two options:

1. Add a compatibility layer to pocketpy to make it compatible with CPython's C API, enabling the direct use of pybind11.
2. Rewrite pybind11 entirely for pocketpy.

Since pocketpy has a very different design from CPython, the first option is not feasible. Therefore, we chose the second option, which means I need to rewrite pybind11 from scratch!!!

# Phase by Phase Synopsis

1. Implement `py::accessor` to manage attribute access.
2. Develop `py::handle` and `py::object` to represent Python objects in C++.
3. Create basic Python types such as `py::int_`, `py::float_`, `py::str`, `py::list`, `py::tuple`, and `py::dict`.
4. Implement built-in functions like `py::getattr`, `py::setattr`, `py::delattr`, `py::hasattr`, and `py::hash` for attribute management.
5. Develop the main logic for casting between C++ and Python types, focusing on the `type_caster` class and `py::cast`.
6. Implement the core logic for function calls, allowing Python functions to be called from C++ and vice versa, with `py::cpp_function` as the key class.
7. Create the module binding functionality, with `py::module` as the central class.
8. Implement class binding, centered around the `py::class_` class.
9. Develop exception handling mechanisms to catch and rethrow exceptions between C++ and Python, with `py::python_error` and `raise_call` as the key components.
10. Write bindings for the Standard Template Library (STL) and operators, encapsulated in `stl.h` and `operators.h`.

> Also, I write a lot of tests to ensure the correctness of the implementation. Detailed contributions can be found in the [gsoc2024-dev](https://github.com/pocketpy/gsoc-2024-dev).

# Future Work

- Support more built-in types and functions.

Currently, there are still some Python objects and functions that don't have corresponding wrappers, such as py::set and py::bytes. Additionally, we can further support functions like py::make_iterator to easily bind iterators.

- Support importing modules from dynamic libraries.

Currently, C++ modules must be statically linked with pocketpy and cannot be imported at runtime. We can support importing modules from dynamic libraries to make the system more flexible.

- Support an option to turn off exceptions and RTTI.

Some users may want to turn off exceptions and RTTI (Run-Time Type Information) to reduce binary size and improve performance. We can provide a way for them to customize error handling so that exceptions can be turned off. Additionally, an alternative method can be used to identify C++ types so that RTTI can be turned off.

# Conclusion

This summer, I had a very enjoyable coding experience. I successfully completed all the goals I had set at the beginning. Throughout this process, I learned a lot about Python and C++. I gained a deeper understanding of many new Python features and their underlying implementations, while also applying much of what I had previously learned about C++ template metaprogramming to concrete situations. Additionally, I developed a better understanding of lifecycle management in cross-language (GC and non-GC) interactions.

Moreover, during this time, pocketpy was also undergoing a code migration from version 1.0 (C++) to 2.0 (C). I needed to ensure that the same code architecture could run on both versions, which deepened my understanding of code design and architecture. It's worth mentioning that I wrote many tests to ensure the correctness of the code, which also gave me more confidence in the migrated code.

I am extremely grateful to my mentors, blueloveTH and Lancern, who provided timely assistance whenever I encountered difficulties.

Going forward, I plan to continue contributing to pocketpy, improving the project while also continuing to learn and enhance my programming skills.