The Package module is a comprehensive Python toolkit designed to enhance the functionality and efficiency of Python applications. This module offers a streamlined approach to various common programming tasks, aiming to reduce complexity and increase productivity for developers. It combines a set of utilities and features that cater to diverse needs, from time management to argument parsing, making it an invaluable asset in a Python programmer's arsenal.

## Direct Functions

In addition to its rich submodules, the Package module also includes several direct functions, which provide core functionalities:

- **LazyModuleLoader**: This class is crafted for on-demand module loading, allowing Python modules to be loaded only when they're actually needed. This lazy loading approach optimizes performance, especially for applications with numerous or heavy dependencies.

- **_execute_python_command**: A utility function designed to execute Python commands or scripts within the same Python environment. It's particularly useful for integrating and running Python code seamlessly, ensuring consistency across different parts of the application.

- **install_dependencies_lst**: A function aimed at simplifying the process of installing a list of Python package dependencies. This automates the installation process, ensuring that all necessary libraries are in place for the application to run smoothly.

- **install_dependencies**: Extends the functionality of `install_dependencies_lst` by providing a comprehensive solution for managing and installing all required dependencies for the Package module. This function ensures that all dependencies are up-to-date and correctly installed, allowing for a hassle-free setup.

# argumint

The `argumint` module is a powerful argument parsing utility designed for creating complex command-line interfaces (CLI). It extends the standard `argparse` library with enhanced functionality, allowing for more intricate command structures and argument validation using Pydantic.

## Exceptions

### ArgumentParsingError

A custom exception class for handling errors in argument parsing.

## Classes

### Argument

Represents a single command-line argument.

#### Parameters
- **name**: Name of the argument.
- **type_**: The type of the argument value.
- **choices**: List of valid choices for the argument.
- **default**: Default value of the argument.
- **help_**: Help text for the argument.

### EndPoint

Defines an endpoint of a command with associated arguments.

#### Methods
- **change_argument**: Modifies an existing argument.
- **replace_argument**: Replaces an existing argument with a new one.
- **call**: Executes the associated function with provided arguments.

### ArgStruct

Manages the structure of nested commands and subcommands.

#### Methods
- **add_command**: Adds a new command.
- **add_subcommand**: Adds a subcommand to an existing command.
- **add_nested_command**: Adds a nested command structure.
- **get_structure**: Returns the current command structure.

### ArguMint

The main class for argument parsing and executing command functions.

#### Methods
- **add_endpoint**: Adds an endpoint to a command path.
- **replace_endpoint**: Replaces an existing endpoint.
- **parse_cli**: Parses the command line and executes the associated function.

## Functions

### _parse_args_native_light

Lightweight native argument parser.

### _parse_args_native

Robust native argument parser with smart typing and Pydantic validation.

### _parse_args_arg_parse

Argument parser using Python's `argparse` library.

## Usage

```python
from aplustools.package.argumint import ArguMint, EndPoint, ArgStruct

# Define a function to handle a specific command
def build_file(path: str, num: int):
    print(f"Building file {path} with number {num}")

# Set up the argument structure
arg_struct = ArgStruct()
arg_struct.add_command("build", {"file": {}})

# Create the ArguMint parser
parser = ArguMint(default_endpoint=lambda: print("Default action"), arg_struct=arg_struct)
parser.add_endpoint("build.file", EndPoint(build_file))

# Parse command line arguments and execute associated function
parser.parse_cli()
```

In this example, `ArguMint` is used to parse command line arguments for a `build file` command. It associates the `build_file` function with the `build.file` path in the command structure. When the user enters the corresponding command, `ArguMint` automatically parses the arguments and executes the `build_file` function with the parsed arguments.

# timid

This module provides several classes for time tracking, each using different functions from Python's standard library to measure time. The classes are designed for various use cases, such as benchmarking or monitoring the duration of tasks.

## Classes

### TimidTimer

A simple timer using `timeit.default_timer` for general-purpose time tracking.

#### Methods
- **start**: Starts the timer.
- **end**: Stops the timer and returns the elapsed time as a `timedelta`.
- **tick**: Returns the time elapsed since the last tick or start.
- **tock**: Returns the time elapsed since the last tock or start.

#### Static Methods
- **test_delay**: Returns the delay introduced by the timer itself.
- **time**: Returns the current time from `default_timer`.

### TimidTimer2

Similar to `TimidTimer` but uses `time.perf_counter_ns` for more precise measurements.

### NormalTimer

A timer class that uses `time.time` for measuring elapsed time, suitable for real-time tracking.

#### Methods
- **start**: Starts the timer.
- **round**: Returns the time elapsed since the last call to `round` or `start`.
- **stop**: Stops the timer and returns the elapsed time.

### LazyTimer

A timer class that uses `time.monotonic_ns` to avoid issues with system clock changes.

#### Methods
- **start**: Starts the timer.
- **round**: Returns the time elapsed since the last call to `round` or `start`.
- **stop**: Stops the timer and returns the elapsed time.

### Timer

A general timer class with configurable output formatting. At the moment this class doesn't work and will raise a NotImplementedError.

#### Methods
- **start**: Starts the timer.
- **tick**: Returns the time elapsed since the last tick or start.
- **tock**: Returns the time elapsed since the last tock or start.
- **end**: Stops the timer and returns the elapsed time.

## Usage Examples

### TimidTimer Example
```python
timer = TimidTimer()
timer.start()
# Perform some operations
elapsed_time = timer.end()
print(f"Elapsed time: {elapsed_time}")
```

### NormalTimer Example
```python
timer = NormalTimer()
timer.start()
# Perform some operations
elapsed_time = timer.stop()
print(f"Elapsed time: {elapsed_time}")
```

These classes provide a convenient and flexible way to measure execution time in Python applications, each optimized for specific timing needs. The `TimidTimer` and `TimidTimer2` are suitable for high-resolution timing, while `NormalTimer` and `LazyTimer` offer more straightforward interfaces for everyday timing tasks.