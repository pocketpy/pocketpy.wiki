# Overview

pocketpy is a lightweight Python interpreter known for its simplicity and portability, but it has long lacked essential tooling support such as debugging and performance profiling. These limitations have constrained its usability in larger projects and hindered developers from effectively testing and optimizing their applications.

This project addresses these gaps by developing a dedicated VS Code extension. Leveraging the Debug Adapter Protocol (DAP), the extension introduces full debugger support for pocketpy, enabling breakpoints, variable inspection, and step-by-step execution within VS Code. In addition, it provides an intuitive line profiler visualization for pkpy applications, allowing developers to analyze and optimize performance directly in their development environment.

# Contributions

The main work of this project can be divided into two parts:

1. **The pocketpy component**: Contributions to the pocketpy core repository, focusing on enhancing runtime capabilities with a cross-platform socket module, a full debugger with DAP (Debug Adapter Protocol) support based on the py_settrace function, and extensions for proactive errors and readiness.

2. **The VSCode extension component**: Development of a VS Code extension that implements DAP protocol support for connecting to the debugger adapter and provides line profiler visualization features.

Regarding your feedback on the diagram, here's an updated version using Mermaid to represent the relationships as a sequence diagram (时序图), showing the interactions and sequence of calls between the modules:

```mermaid
sequenceDiagram
    participant pocketpy
    participant PySettrace as py_settrace
    participant DebuggerServer as Debugger Server (DAP module)
    participant Socket as Socket Module
    participant DebuggerCore as Debugger Core

    pocketpy->>PySettrace: Provides callback function
    DebuggerServer->>PySettrace: Registers callback
    DebuggerServer->>Socket: Calls for read/send info
    Socket->>DebuggerServer: Receives/sends messages
    DebuggerServer->>DebuggerServer: Parses DAP request
    DebuggerServer->>DebuggerCore: Calls to parse and save frame stack info (from py_Frame struct)
    DebuggerCore->>DebuggerServer: Returns formatted DAP types
```
## pocketpy Component

Repository: [pocketpy/pocketpy](https://github.com/pocketpy/pocketpy)  
My Contributions: [My PRs](https://github.com/pocketpy/pocketpy/pulls?q=is%3Apr+author%3Alightovernight)

This part of the work focuses on contributions made directly to the **pocketpy** core repository. The goal was to enhance its runtime capabilities and extend it with essential developer tools, particularly debugging support through the Debug Adapter Protocol (DAP). My contributions mainly include the following:

1. **Cross-Platform Socket Module**: Built a robust networking module with features including:

   * Socket creation specifying family, type, and protocol.
   * Binding to hostnames/ports, listening with backlog, and accepting connections (with client details).
   * Connecting to servers, sending/receiving data with buffers and limits.
   * Closing sockets, setting blocking/non-blocking modes, handling invalids, and retrieving error codes.

2. **Full Debugger with DAP Support**: Integrated a comprehensive debugger with:

   * DAP requests like initialize, setBreakpoints, attach, launch, next, stepIn, stepOut, continue, stackTrace, scopes, variables, threads, configurationDone, ready, evaluate, exceptionInfo.
   * Events such as exited with code, stop by reason, output by category, and initialized.
   * Core functionalities including breakpoints, variable inspection/expansion, stack traces, expression evaluation, and exception pausing.
   * Seamless interaction with VSCode via DAP.

3. **DAP Extension for Proactive Errors and Readiness**: Extended protocol for:

   * Server-initiated error messages via custom "pkpy/fatalError" events.
   * Support for custom "ready" requests.
   * Enhanced real-time debugging and readiness verification.


## VSCode Extension Component

Repository: [pocketpy/pocketpy-vscode-extension](https://github.com/pocketpy/pocketpy-vscode-extension)  
Available for download: [pocketpy on VSCode Marketplace](https://marketplace.visualstudio.com/items?itemName=pocketpy.pocketpy)

Complementing the core debugger implementation, this part of the project focuses on the **VS Code extension**. The extension bridges the pocketpy debugger with the editor, providing developers with an accessible and efficient workflow. It not only implements DAP support but also introduces performance profiling features through line profiler visualization. The main contributions are as follows:

1. **DAP Protocol Support**: Handles standard and custom DAP for flexible debugging, with features including:

   * Support for launch and attach modes.
   * Custom 'ready' request for verifying debugger readiness.
   * Timeout detection to handle startup failures in launch mode.
   * Adaptations for server constraints, ensuring reliable connections.

2. **Line Profiler Visualization**: Provides features such as:

   * Loading and displaying profiler files in VSCode.
   * Locking associated files to prevent unintended modifications.
   * Exiting the mode via Esc key or right-click context menu.

# Visual Demonstrations

This section showcases the final frontend effects and user interfaces from the VSCode extension.

- **Debugger Interface in Action**:
  
  ![dbg](https://github.com/user-attachments/assets/60afbb8c-8327-4aef-9c8c-675030ba2d35)
  
- **Line Profiler**:
  
  ![lp](https://github.com/user-attachments/assets/2f0ef304-ac26-49b7-9527-36f0dd660ef4)
  
- **Exception Breakpoint**:
  
  ![excbp](https://github.com/user-attachments/assets/0adf1f56-895e-4d6f-8c3f-b49023a5e619)

# Future Work

Based on the current business requirements, the maturity of the debugger implementation, and the issues encountered during practical testing, no new features are planned for the near term. Future work will primarily focus on addressing the following aspects:
1. **Occasional assertion failures**: Running the same application sometimes triggers assertion errors, though the issue cannot yet be reproduced consistently.
2. **Lack of automated testing**: A comprehensive automated testing framework for the debugger has not been established, and testing is still performed manually.
3. **Limited test coverage**: Current testing is based on a small set of cases, meaning potential issues may still exist. Continuous monitoring of user reports and timely bug fixes are required.
4. **Performance and memory profiling**: No framework has been built for performance and memory usage analysis of the debugger. There is room for further optimization.
5. **Error handling mechanism**: Error handling currently relies on assertions, printed error messages, and program exit. A more robust error recovery mechanism needs to be developed.
6. **DAP protocol inconsistencies**: During testing, VS Code occasionally sends DAP requests that do not follow the standard `threads → stackTrace` sequence. It is unclear whether this behavior is specified in the DAP protocol or a potential bug in VS Code.
7. **Extension conflicts**: There have been user reports of VS Code sending non-compliant DAP requests (e.g., `variablesReference` set to 0). Investigation suggests this is caused by conflicts with the `Python Debugger` extension, though the root cause remains unclear. Currently, the debugger does not handle such malformed requests.
8. **Line profiler visualization limitations**: At present, line profiler visualization relies on CSS injection because VS Code has not yet provided the required APIs. It is not clear whether this approach may cause compatibility issues in certain VS Code versions. Continuous monitoring of VS Code’s release notes is required to track the availability of new APIs.

# Conclusion

This summer project has been a highly rewarding experience, allowing me to gain both technical expertise and a deeper understanding of software development practices. During the implementation of the Debug Adapter Protocol (DAP), a JSON-based RPC framework, I encountered the limitations of the C language in practice. This process not only highlighted C’s constraints but also gave me a greater appreciation of the advanced features offered by other programming languages.

To improve the extensibility of the debugger module, I applied a range of macro techniques in C. These methods successfully enhanced flexibility while also broadening my knowledge of the C macro system and its real-world applications.

In the development of the VS Code extension, I strengthened my understanding of TypeScript’s language features. Comparing this experience with my work in C provided valuable insight into the design choices behind TypeScript. Furthermore, exploring the VS Code API significantly improved my ability to investigate and resolve technical challenges. It also taught me how to balance project requirements with the inherent constraints of an API, ensuring that the solutions implemented were both practical and efficient.

I am especially grateful to my mentors, [@blueloveTH](https://github.com/blueloveTH) and [@zhs628](https://github.com/zhs628), for their timely guidance regarding pocketpy and for their thoughtful discussions on aligning technical solutions with business needs.

Looking ahead, I will continue maintaining the debugger and VS Code extension, addressing reported issues, refining existing features, and introducing improvements to ensure long-term stability and usability.


