This report summarizes my work during GSoC 2024, on the project **Adding the NumPy Module with core feature set to pocketpy**.

## About Me

I am [Anurag Bhat](https://github.com/faze-geek), a fourth-year undergraduate student pursuing a major in Computer Science from the Indian Institute of Technology (IIT) Jodhpur. I'm particularly interested in the fields of mathematics, algorithms and fast computations.
I usually work on open source PyData repositories and would love to contribute and collaborate on interesting projects.

## Overview
**`pocketpy`** is a lightweight Python interpreter primarily designed for game scripting, boasting a vast feature set encompassing various Python modules. It's competitive performance and elegant syntax have made it a user choice for scientific computations. To enhance its capabilities, this project focuses on adding the core feature set from the **`NumPy`** library to **`pocketpy`**.

For an in depth understanding of the idea, you can go through my submitted [proposal](https://docs.google.com/document/d/1N4hVX-nzM6jffhwt5d3Av6VljYRDrLSdLh6lnVHM1HA/edit). The project focused on adding the core routines of **`NumPy`**, namely the **array** and the **random** module to **`pocketpy`**. 

## Phase by Phase Synopsis

**1.** **Community Bonding**
* Go through the **pocketpy** codebase and documentation.
* Understand the relevant libraries required for my project : \
a. **[xtensor](https://github.com/xtensor-stack/xtensor)** \
b. **[pybind11](https://github.com/pybind/pybind11)**

**2.** **Phase 1**
* Prepare a **C++ numpy equivalent API**, by wrapping around xtensor classes.
* Figure out how the C++ template implementations will be exposed to the python side, essentially a **dispatch mechanism**.

**3.** **Phase 2**
* Write bindings for a common target, referred to as the **`ndarray_base`** class.
* Implement **detailed classes** for each **[numpy dtype](https://numpy.org/doc/stable/reference/arrays.dtypes.html)**, deriving from the common base.
* Write **robust** and **isolated** tests for each implementation.

**4.** **Phase 3**
* Make custom implementations to **optimize disk space** and **improve xtensor results**.
* Resolve bugs which come up during testing and prepare final pull requests for **`pocketpy v1.x`** / **`pocketpy v2`**.

## Functionality 

| Name                | List                                                                                         | Supported|
| ---------------     | -------------------------------------------------------------------------------------------- | ---------|
| _Dtype_             | `bool`, `int8/int16/int32/int64`, `float32/float64`, `double`                                | ✅       |
| _Classes_           | `ndarray`, `random`                                                                          | ✅       |
| _Properties_        | `dtype`, `ndim`, `size`, `shape`                                                             | ✅       |
| _Binary Op._        | `add`, `sub`, `mul`, `truediv`, `pow`, `matmul`, `getitem`, `setitem`, `len`, `eq`, `ne`     | ✅       |  
| _Bitwise Op._       | `and`, `or`, `xor`, `invert`                                                                 | ✅       |                 
| _Representation_    | `repr`, `str`                                                                                | ✅       |
| _Boolean Op._       | `all`, `any`                                                                                 | ✅       | 
| _Aggregation_       | `sum`, `prod`, `min`, `max`, `mean`, `std`, `var`                                            | ✅       |
| _Search / Sort_     | `argmin`, `argmax`, `sort`, `argsort`                                                        | ✅       |      
| _Shape Manipulation_| `reshape`, `resize`, `repeat`, `squeeze`, `transpose`, `flatten`                             | ✅       | 
| _Miscellaneous_     | `astype`, `copy`, `tolist`                                                                   | ✅       | 
| _Array Creation_    | `array`, `ones`, `zeros`, `identity`, `full`, `arange`, `linspace`                           | ✅       |
| _Trigonometry_      | `sin`, `cos`, `tan`, `arcsin`, `arccos`, `arctan`                                            | ✅       | 
| _Exponent_          | `exp`, `log`, `log2`, `log10`                                                                | ✅       |
| _Rounding_          | `ceil`, `floor`, `round`                                                                     | ✅       |  
| _Miscellaneous_     | `abs`, `concatenate`, `allclose`                                                             | ✅       | 
| _Random No. Gen._   | `rand`, `randn`, `randint`, `uniform`                                                        | ✅       |

## Contributions
* **Issues** - These are the issues I faced throughout my coding period. You can have a look at them [here](https://github.com/pocketpy/gsoc-2024-dev/issues?q=is%3Aissue+author%3Afaze-geek).
* **Pull Requests** - These are the PR's I made throughout my coding period. You can have a look at them [here](https://github.com/pocketpy/gsoc-2024-dev/pulls?q=is%3Apr+author%3Afaze-geek).

  You can have a look at the final code submission to **pocketpy** main **[here](https://github.com/pocketpy/pocketpy/pull/303)**.

## Future Work 
**1.**  Write bindings for `dtypes` which are already supported in our C++ API. These include the following -
* Un-signed datatypes: **`uint8`**, **`uint16`**, **`uint32`**, **`uint64`**.
* Complex datatypes: **`complex64`**, **`complex128`**.

  These `dtypes` are present in **`numpy.hpp`** include file and work with most of the implemented functionality. Although I could not expose them to python falling short of time, I believe this would be a relatively easy task. I plan to do attempt this soon.

**2.**  Investigate slower build in Windows MSVC machines. Some potential reasons for that are -
* Slow **xtensor** implementations or inclusion of many interlinked external headers.
* Our dispatch mechanism logic is slow. We can try dispatching on the python side directly and check if that eases out the build time.
* Custom **pybind** implementation in **pocketpy** is slow. Since the numpy code was first implemented for original pybind11 and then modified in accordance with our pybind, this can be tested and ruled out with relative ease.

  The best method for accurately figuring this out is to use build profilers. Throughout GSoC I did my development on a MAC OS, so I never fell prey to slower builds but I do plan to get my hands on a Windows MSVC machine and try this out. If there are any bottlenecks, I would like to report and get them fixed.

**3.** Add pressure tests to check the robustness of **numpy** and find possible memory leaks in **pybind11**.


## Conclusion
I am quite satisfied with the current state of the **numpy** project right now. My overall target of adding an end to end numerical module to pocketpy by the end of this summer seems closer than ever. The next phase of development should target improving build speed, low level optimizations and heavy testing.

My tenure lived upto its expectation. I had an amazing experience past summer working for **pocketpy**. Coming from a python heavy skillset, I got to learn C++ from the ground level up. Learning the nitty-gritties of CMake and building executables was definitely the most fun and challenging part. 

I am highly grateful to my mentor, [blueloveTH](https://github.com/blueloveTH) for being flexible and allowing me to deviate from the proposed project plan whenever needed. I would also like to thank other contributors like [ykiko](https://github.com/16bit-ykiko) for being readily available and always teaching me instead of directly telling the answer to my doubts.

I plan to keep contributing to **pocketpy**, trying to finish the work proposed in the future work. I would also like to pitch in as a co-mentor for GSoC'25.