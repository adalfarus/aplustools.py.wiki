The `logs` module is designed to provide a custom logging utility for applications. It offers a versatile `Logger` class, alongside several functions and utilities to manipulate and monitor stdout, facilitating comprehensive logging of program activities to both a log file and the console.

## Classes

### Logger

The `Logger` class provides a way to capture and log messages to a specified file and optionally to the standard output.

#### Initialization:
```python
logger = Logger(filename="Default.log", show_time=True, capture_print=True, 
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

## Functions

### monitor_stdout

```python
monitor_stdout(log_file: Optional[str]=None, logger: Optional[Logger]=None) -> Union[TextIO, Logger]
```
Monitors and logs stdout messages based on given parameters.

- `log_file` (Optional[str]): The name of the log file.
- `logger` (Optional[Logger]): An instance of the Logger class.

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

# Monitor stdout with a custom log file
monitor_stdout(log_file="stdout.log")

# Use custom print function
cprint("This is a custom print message.")

# Overwrite standard print function
overwrite_print()

# Now, print function behaves like cprint
print("This behaves like cprint now.")
```