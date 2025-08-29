This report summarises my work during GSoC 2025 on the project **Implementing Core Operators and Neural Network Primitives in cTensor**, a lightweight C11 tensor library for `pocketpy`.

## About Me

I am Advait Gaur, currently a final-year undergraduate student pursuing a major in Computer Science and Technology at IIT Jodhpur. I'm passionate about low-level systems programming, machine learning, and performance optimisation. I enjoy building efficient tools from the ground up and was excited to contribute to a project with a direct impact on embedded ML.

## Overview

**cTensor** is a compact tensor computation library written in C11, designed by the `pocketpy` organisation for resource-constrained devices like microcontrollers and mobile phones. It aims to provide automatic differentiation and a dynamic compute graph for on-device training and inference.

My project's goal was to build out the core functionality of this new library. Starting from a basic prototype, I implemented a comprehensive suite of mathematical operators, neural network layers, loss functions, and optimisers, transforming `cTensor` into a functional deep learning framework.

## Phase-by-Phase Synopsis

- **Community Bonding Period**
   
   The community bonding period was dedicated to establishing the essential infrastructure for robust development and testing. The primary focus was:
   
   - Creating a comprehensive [test suite](https://github.com/pocketpy/cTensor/blob/test/tests/README.md) to validate the correctness of tensor operators. This was a crucial step to enable test-driven development for all future contributions.

- **Phase 1: Core Operator and Utility Implementation.**
   
   The first official coding phase focused on expanding the library's fundamental capabilities and adding essential utilities for graph manipulation and training.
   
   - Established the core `Tensor` struct and memory allocation patterns.
   - Implemented a robust `cten_elemwise_broadcast` function to handle operations on tensors with different shapes.
   - Implemented fundamental mathematical operators, including element-wise arithmetic (`add`, `sub`, `mul`, `div`, `pow`) and matrix multiplication (`matmul`).
   - Developed initial neural network primitives: `nn_linear` layer, `Glorot` weight initialisation, `ReLU`/`Sigmoid` activations, and `CrossEntropy` loss.
   - Added essential reduction operations (`sum`, `mean`, `max`, `min`) and search functions (`argmax`) to enable basic model training and evaluation.
   - Broadened the set of unary mathematical operators with `Tensor_square` and `Tensor_reciprocal`.
   - Integrated a suite of mathematical functions, including `log`, `exp`, and trigonometric operations (`sin`, `cos`, `tan`)
   - Completed the core operator set with `Tensor_neg` and `Tensor_abs`.
   
- **Phase 2: Advanced Optimisers and Neural Network Components**
   
   The second phase shifted focus to production-grade features, primarily advanced optimisers and a richer set of neural network components.
   
   - Expanded the mathematical capabilities with advanced operators (`log`, `exp`, trigonometric functions) and utilities (`detach`, `unsqueeze`, `reduce_gradient_for_broadcasting`).
   - Expanded the library's versatility by adding more standard loss functions, including `nn_mse_loss`, `nn_mae_loss`, and `nn_huber_loss`.
   - Broadened the set of available activation functions with `nn_tanh`, `nn_elu`, and `nn_selu` to provide users with more tools for model creation.
   - The major milestone of this phase was the implementation of a suite of modern optimisers beyond basic SGD: **Adam**, **RMSProp**, and **AdaGrad**, including support for `weight_decay` .
   - Added critical training stability features, most notably a comprehensive **Gradient Clipping** implementation.

## Functionality

| Name | List | Supported |
| --- | --- | --- |
| **Core Structs** | `Tensor`, `GradNode`, `TensorMaxMinResult` | ✅ |
| **Autograd** | `Tensor_backward`, `requires_grad`, `detach` | ✅ |
| **Tensor Creation** | `Tensor_new`, `zeros`, `ones`, `Glorot_init` | ✅ |
| **Binary Op.** | `add`, `sub`, `mul`, `div`, `pow`, `matmul` | ✅ |
| **Unary Op.** | `neg`, `abs`, `square`, `reciprocal` | ✅ |
| **Aggregations** | `sum`, `mean`, `max` (with indices), `min` (with indices) | ✅ |
| **Search / Sort** | `argmax` | ✅ |
| **Shape Ops** | `transpose`, `unsqueeze` | ✅ |
| **NN: Layers** | `nn_linear` | ✅ |
| **NN: Activations** | `ReLU`, `Sigmoid`, `Tanh`, `ELU`, `SELU`, `Softmax` | ✅ |
| **NN: Loss** | `CrossEntropy`, `MSE`, `MAE`, `Huber` | ✅ |
| **NN: Math** | `log`, `exp`, `sin`, `cos`, `tan` | ✅ |
| **Optimizers** | `SGD`, `Adam`, `RMSProp`, `AdaGrad` | ✅ |
| **Training Utils** | `Gradient Clipping`, `Evaluation Mode,` `Weight Decay` | ✅ |

## Contributions

- **Pull Requests**: You can view a complete list of my pull requests for this project [here](https://github.com/pocketpy/cTensor/issues?q=is%3Apr+author%3AAdvaitgaur004).
- You can view the final code submission to the `cTensor` main branch [here](https://github.com/pocketpy/cTensor/pull/40).

---

## Validation on a Cortex-M3 Microcontroller

To validate `cTensor`'s core promise of operating on resource-constrained devices, the library was deployed in a bare-metal simulation targeting a popular microcontroller architecture.

- **Environment:** An ARM Cortex-M3 (STM32F103ZE) was simulated using the industry standard Keil MDK.
    <img width="800" height="600" alt="image-1" src="https://github.com/user-attachments/assets/f1aa914a-ebe0-4a04-a259-6e35f17d8063" />

- **Task:** A simple neural network was built with `cTensor` to perform classification on the classic [Iris dataset](https://github.com/pocketpy/cTensor/blob/main/src/iris_dataset.c).  The complete Keil project for this simulation is publicly available at: [PrimedErwin/cTensor_Cortex_SIM](https://github.com/PrimedErwin/cTensor_Cortex_SIM).
- **Result:** After running the inference task, the model achieved a **classification accuracy of 90%** successfully matching the performance of the same model on a desktop machine. This result validates the numerical correctness of the implemented operators, loss functions, and the overall framework in a true bare-metal context.
   <img width="828" height="425" alt="image-2" src="https://github.com/user-attachments/assets/f99dfb0a-0c79-458f-8f7e-ca67e04c915a" />

This successful test confirms that `cTensor` It is not just a theoretical library but a viable tool for on-device ML, capable of running real-world inference tasks on memory-limited hardware.

## GSoC Pull Request Timeline

### Before Community Bonding Period
* [[Feat] Add CMake configuration for cTensor project](https://github.com/pocketpy/cTensor/pull/5)  
* [[Fix] Fixed Main.c](https://github.com/pocketpy/cTensor/pull/9)  

### Community Bonding Period
* [[Feat] Add Test Suite for cTensor](https://github.com/pocketpy/cTensor/pull/14)  
* [[Doc] Update README.md with CI/CD Information and Feature Status](https://github.com/pocketpy/cTensor/pull/15)  

### Phase 1: Core Operators and Utilities
* [[Extended] Test Cases for initial 7 Operators + Macro Functionality](https://github.com/pocketpy/cTensor/pull/16)  
* [[Feat] New Operators — Power, Square, Reciprocal, Division](https://github.com/pocketpy/cTensor/pull/17)  
* [[Fix] Update tolerance precision to 4 and adjust test results](https://github.com/pocketpy/cTensor/pull/18)  
* [[Fix] Correct gradient calculation for broadcasting + add backward tests](https://github.com/pocketpy/cTensor/pull/19)  
* [[Extended] Add test cases for Div, Pow, Reciprocal, and Square](https://github.com/pocketpy/cTensor/pull/20)  
* [[Fix] Broadcasting mechanism aligned with PyTorch scheme](https://github.com/pocketpy/cTensor/pull/21)  
* [[Feat] Backwards pass for Sub, ReLU, and Linear ops](https://github.com/pocketpy/cTensor/pull/22)  
* [[Feat] Autograd support for Min and Max tensor operations](https://github.com/pocketpy/cTensor/pull/23)  
* [[Fix] Stabilize backpropagation for Sum and Mean](https://github.com/pocketpy/cTensor/pull/24)  
* [[Fix] Broadcasting in Division and Power operations + tests](https://github.com/pocketpy/cTensor/pull/25)  
* [[Doc] Update README to reflect implementation status](https://github.com/pocketpy/cTensor/pull/27)  
* [[Feat] Add standard activation functions](https://github.com/pocketpy/cTensor/pull/28)  
* [[Feat] Implement `Tensor_abs` operator + tests](https://github.com/pocketpy/cTensor/pull/29)  
* [[Feat] Add MSE, MAE, and Huber loss functions](https://github.com/pocketpy/cTensor/pull/30)  

### Phase 2: Optimisers and Neural Network Components
* [[Fix] Correct Softmax gradient](https://github.com/pocketpy/cTensor/pull/31)  
* [[Test] Add Softmax forward and backward tests](https://github.com/pocketpy/cTensor/pull/32)  
* [[Feat] Add AdaGrad, RMSProp, and Adam optimizers](https://github.com/pocketpy/cTensor/pull/33)  
* [[Feat] Implement SGD with Momentum (SGDM)](https://github.com/pocketpy/cTensor/pull/34)  
* [[Feat] Add weight decay support for all optimizers](https://github.com/pocketpy/cTensor/pull/35)  
* [[Feat] Gradient clipping utilities for neural network training](https://github.com/pocketpy/cTensor/pull/36)  

### Final Documentation and Cleanup
* [[Style] Enforce consistent code formatting](https://github.com/pocketpy/cTensor/pull/37)  
* [[Cleanup] Tidy up the build script](https://github.com/pocketpy/cTensor/pull/38)  
* [[Doc] Add API documentation to `cten.h`](https://github.com/pocketpy/cTensor/pull/39)  

## Future Work
1. **Performance Profiling and Optimisation:**
   - Establish a formal benchmarking suite to identify performance bottlenecks in key operators like `matmul` and convolutions.
   - Investigate SIMD (Single Instruction, Multiple Data) optimisations where applicable to accelerate computations on compatible hardware.
2. **Advanced Layer Support:**
   - Implement convolutional layers (`Conv2D`) and pooling layers (`MaxPool2D`), which are essential for computer vision tasks.
   - Add support for recurrent layers (`RNN`, `LSTM`) for sequence processing.
3. **Broadcasting for `matmul`:** While element-wise broadcasting is implemented, extending this powerful feature to matrix multiplication would significantly improve flexibility and align `cTensor` more closely with libraries like PyTorch and NumPy.

## Future Work

1. **Performance Profiling and Optimisation:**
   - Establish a formal benchmarking suite to identify performance bottlenecks in key operators like `matmul` and convolutions.
   - Investigate SIMD (Single Instruction, Multiple Data) optimisations where applicable to accelerate computations on compatible hardware.
2. **Advanced Layer Support:**
   - Implement convolutional layers (`Conv2D`) and pooling layers (`MaxPool2D`), which are essential for computer vision tasks.
   - Add support for recurrent layers (`RNN`, `LSTM`) for sequence processing.
3. **Broadcasting for `matmul`:** While element-wise broadcasting is implemented, extending this powerful feature to matrix multiplication would significantly improve flexibility and align `cTensor` more closely with libraries like PyTorch and NumPy.

## Conclusion

I am extremely proud of the progress made on `cTensor` this summer. We successfully achieved the goal of building a functional, C-based deep learning library with automatic differentiation. The project was a fantastic learning experience, pushing my understanding of C programming, memory management, and the intricate mathematics behind neural networks. The biggest challenge was designing a clean, extensible API for gradient calculations while keeping the C implementation lightweight and performant.

I am immensely grateful to my mentors, [PrimedErwin](https://github.com/PrimedErwin), [Anurag Bhat](https://github.com/faze-geek) and [blueloveTH](https://github.com/blueloveTH) for their continuous guidance, insightful feedback, and for giving me the autonomy to explore and solve complex problems. I also want to thank the entire `pocketpy` community for being so welcoming and supportive.

I plan to continue contributing to `cTensor`, focusing on the areas outlined in the future work. I am excited to see it being used in real-world embedded applications.