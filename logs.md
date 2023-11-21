The `logs` module is designed to provide a custom logging utility for applications. It offers a versatile `Logger` class, alongside several functions and utilities to manipulate and monitor stdout, facilitating comprehensive logging of program activities to both a log file and the console.

## Classes

### Logger

The `Logger` class provides a way to log messages to a specified file and optionally to the standard output.

#### Initialization:
```python
logger = Logger(filename="Default.log", show_time=True, print_log_to_stdout=True)
```

- `filename` (str): The name of the log file to which messages will be logged.
- `show_time` (bool): Whether to prefix logged messages with a timestamp.
- `print_log_to_stdout` (bool): Whether to also log messages to stdout alongside the log file.

#### Methods:

- `_add_timestamp(message: str) -> str`: Adds a timestamp to the message if `show_time` is True.
- `log(message: str)`: Logs a message to the file and optionally to stdout.
- `_write_to_stdout(message: str)`: Writes message to stdout.
- `close()`: Closes the log file and restores the original stdout, if overwritten. The __del__ dunder method also points to this.

### PrintLogger

The `PrintLogger` class extendst the `Logger` class with a way to capture messages and use them as logs.

#### Initialization:
```python
logger = PrintLogger(filename="Default.log", show_time=True, capture_print=True, 
                overwrite_print=True, print_passthrough=True, print_log_to_stdout=True)
```

- `filename` (str): The name of the log file to which messages will be logged.
- `show_time` (bool): Whether to prefix logged messages with a timestamp.
- `capture_print` (bool): Whether to capture and log messages printed to stdout.
- `overwrite_print` (bool): Whether to overwrite the standard print function.
- `print_passthrough` (bool): Whether to pass through the print statements to stdout while logging.
- `print_log_to_stdout` (bool): Whether to also log messages to stdout alongside the log file.

#### Methods:

- `_add_timestamp(message: str) -> str`: Adds a timestamp to the message if `show_time` is True.
- `log(message: str)`: Logs a message to the file and optionally to stdout.
- `_check_content(content: str)`: Checks the content from stdout traffic.
- `_write_to_stdout(message: str)`: Writes message to stdout.
- `write(message: str)`: Original write, here to catch any stdout traffic.
- `flush()`: Handles the flush command by doing nothing.
- `close()`: Closes the log file and restores the original stdout, if overwritten.

### TypeLogger

The `TypeLogger` class inherits from the `PrintLogger` class and adds types to the logs, that can be filtered by and displayed.

#### Initialization:
```python
logger = TypeLogger(filename="Default.log", show_time=True, capture_print=True, 
                overwrite_print=True, show_type=True, cassify_type_func=classify_type_stan, 
                print_passthrough=True, print_log_to_stdout=True, use_type=True, cu_type=LogType.ANY)
```

- `filename` (str): The name of the log file to which messages will be logged.
- `show_time` (bool): Whether to prefix logged messages with a timestamp.
- `capture_print` (bool): Whether to capture and log messages printed to stdout.
- `overwrite_print` (bool): Whether to overwrite the standard print function.
- `show_type` (bool): Whether to show the type in terminal and logs.
- `cassify_type_func` (function): A function that classifies messages and gives them a type.
- `print_passthrough` (bool): Whether to pass through the print statements to stdout while logging.
- `print_log_to_stdout` (bool): Whether to also log messages to stdout alongside the log file.
- `use_type` (bool): If this isn't enabled types will never be used.
- `cu_type` (LogType): Which Type(s) to filter out.

#### Methods:

- `classify_type_func(...)`: Property functions.
- `cu_type(...)`: Property functions.
- `_add_type(message: str) -> str:`: Extends the _add_timestamp method.
- `_add_timestamp(message: str) -> str`: Adds a timestamp to the message if `show_time` is True and calls the _add_type method, if show_type is True.
- `log(message: str)`: Logs a message to the file and optionally to stdout.
- `_check_content(content: str)`: Checks the content from stdout traffic.
- `_write_to_stdout(message: str)`: Writes message to stdout.
- `write(message: str)`: Original write, here to catch any stdout traffic.
- `flush()`: Handles the flush command by doing nothing.
- `close()`: Closes the log file and restores the original stdout, if overwritten.

## Functions

### overwrite_logtype()

```python
overwrite_logtype(new_logtype: Type[LogType]):
```
Overwrites the LogType class with your custom one.

- `new_logtype` (Type[LogType]): A subclass of LogType.

### classify_type_stan

```python
classify_type_stan(message: str) -> LogType:
```
The standart type classification function.

- `message` (str): A message.

Returns an instance of the LogType enum class.

### monitor_stdout

```python
monitor_stdout(log_file: Optional[str]=None, logger: Optional[Type[Logger]]=None) -> Union[TextIO, Logger]
```
Monitors and logs stdout messages based on given parameters.

- `log_file` (Optional[str]): The name of the log file.
- `logger` (Optional[Type[Logger]]): A subclass of the Logger class. Do not use the Logger class directly!

Returns an instance of the Logger class with stdout being monitored and logged.

### cprint

```python
cprint(*args, sep=' ', end='\n', file=None, flush=False)
```
A custom print function that concatenates all the items passed to it and prints the result using the original print function.

### overwrite_print

```python
overwrite_print()
```
Overwrites the standard print function with the custom `cprint` function defined in the module.

## Usage Examples

```python
from aplustools.logs import Logger, monitor_stdout, cprint, overwrite_print

# Create a Logger instance
logger = Logger(filename="app.log")

# Log a message
logger.log("This is a log message.")

# Close the logger
logger.close()

# Monitor stdout with a custom log file
plogger = monitor_stdout(log_file="stdout.log")

# Print something, that will then get captured and logged
print("Log me!")

# This can also still log
plogger.log("Log me 2.0!")

# Close the logger
plogger.close()

# Add TypeLogger

# Use custom print function
cprint("This is a custom print message.") # Deprecated, this will be removed in 0.1.4

# Overwrite standard print function
overwrite_print() # Deprecated, this will be removed in 0.1.4

# Now, print function behaves like cprint
print("This behaves like cprint now.") # Deprecated, this will be removed in 0.1.4
```