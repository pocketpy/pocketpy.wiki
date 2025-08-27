# Overview
The primary goal of this project is to provide full debugger support for pocketpy, enabling users to conveniently debug pocketpy applications within VS Code. In addition, the project aims to deliver an intuitive line profiler visualization tool for pkpy applications, allowing users to efficiently analyze and optimize performance directly in VS Code.

# Contributions

My work is divided into two main components: pocketpy and VSCode extension. For more details, see the repositories and my contributions linked below.

## pocketpy Component

Repository: [pocketpy/pocketpy](https://github.com/pocketpy/pocketpy)  
My Contributions: [My PRs](https://github.com/pocketpy/pocketpy/pulls?q=is%3Apr+author%3Alightovernight)

1. **Cross-Platform Socket Module**: Built a robust networking module with features including:
   - Socket creation specifying family, type, and protocol.
   - Binding to hostnames/ports, listening with backlog, and accepting connections (with client details).
   - Connecting to servers, sending/receiving data with buffers and limits.
   - Closing sockets, setting blocking/non-blocking modes, handling invalids, and retrieving error codes.

2. **Full Debugger with DAP Support**: Integrated a comprehensive debugger with:
   - DAP requests like initialize, setBreakpoints, attach, launch, next, stepIn, stepOut, continue, stackTrace, scopes, variables, threads, configurationDone, ready, evaluate, exceptionInfo.
   - Events such as exited with code, stop by reason, output by category, and initialized.
   - Core functionalities including breakpoints, variable inspection/expansion, stack traces, expression evaluation, and exception pausing.
   - Seamless interaction with VSCode via DAP.

3. **DAP Extension for Proactive Errors and Readiness**: Extended protocol for:
   - Server-initiated error messages via custom "pkpy/fatalError" events.
   - Support for custom "ready" requests.
   - Enhanced real-time debugging and readiness verification.

## VSCode Extension Component

Repository: [pocketpy/pocketpy-vscode-extension](https://github.com/pocketpy/pocketpy-vscode-extension)  
Available for download: [pocketpy on VSCode Marketplace](https://marketplace.visualstudio.com/items?itemName=pocketpy.pocketpy)

1. **DAP Protocol Support**: Handles standard and custom DAP for flexible debugging, with features including:
   - Support for launch and attach modes.
   - Custom 'ready' request for verifying debugger readiness.
   - Timeout detection to handle startup failures in launch mode.
   - Adaptations for server constraints, ensuring reliable connections.

2. **Line Profiler Visualization**: Provides features such as:
   - Loading and displaying profiler files in VSCode.
   - Locking associated files to prevent unintended modifications.
   - Exiting the mode via Esc key or right-click context menu.

# Visual Demonstrations

This section showcases the final frontend effects and user interfaces from the VSCode extension, including debugging sessions and profiler visualizations.

- **Debugger Interface in Action**:
  
  ![dbg](https://github.com/user-attachments/assets/60afbb8c-8327-4aef-9c8c-675030ba2d35)
  
- **Line Profiler**:
  
  ![lp](https://github.com/user-attachments/assets/2f0ef304-ac26-49b7-9527-36f0dd660ef4)
  
- **Exception Breakpoint**:
  
  ![excbp](https://github.com/user-attachments/assets/0adf1f56-895e-4d6f-8c3f-b49023a5e619)

# Conclusion
I spent a productive summer vacation immersed in technical projects that significantly enhanced my skills. During the implementation of the Debug Adapter Protocol (DAP), a JSON-based RPC framework, I encountered the inherent limitations of the C language firsthand, which deepened my appreciation for the advanced mechanisms offered by other programming languages.

To improve the extensibility of the debugger module, I leveraged a variety of macro techniques in C. This approach not only achieved the desired flexibility but also expanded my understanding of C's macro system and its practical applications.

Shifting to the development of the VSCode extension, I gained valuable insights into TypeScript's language features. By contrasting this with my experience in C programming, I better comprehended the rationale behind TypeScript's design choices.

Furthermore, exploring the VSCode API honed my research abilities, equipping me with strategies to tackle complex problems methodically. It also taught me how to effectively balance project requirements with the API's inherent constraints, ensuring practical and efficient solutions.

I extend my sincere gratitude to my mentors, [@blueloveTH](https://github.com/blueloveTH) and [@zhs628](https://github.com/zhs628), for their timely responses to my queries about pocketpy and for their collaborative discussions on navigating business needs and technical trade-offs.

Looking ahead, I am committed to ongoing maintenance of the debugger and VSCode extension, incorporating new features as needed and addressing any emerging bugs to sustain their reliability.



