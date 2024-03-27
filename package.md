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