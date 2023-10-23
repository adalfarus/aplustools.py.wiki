The Environment module provides utilities to interact with the filesystem, manage paths, and work with directories and files. It offers functionalities to change the working directory, manage paths, check directory/file status, and perform file operations like copy, move, and rename.

## Functions

### Working Directory Management

- `set_working_dir_to_main_script_location()`: Sets the current working directory to the location of the main script or executable, considering whether the script is frozen using PyInstaller or is running as a normal Python script.
- `change_working_dir_to_script_location()`: Changes the current working directory to the script directory.
- `change_working_dir_to_temp_folder()`: Changes the current working directory to the system's temporary folder.
- `change_working_dir_to_userprof_folder(folder: str)`: Changes the current working directory to a specified folder within the user's profile directory.

### Path Utilities

- `absolute_path(relative_path: str, file_path: str) -> str`: Returns the absolute path given a relative path and a file path.
- `remv(paths: Union[str, list])`: Removes files or directories specified by paths.
- `contains_only_directories(path: str) -> bool`: Checks if a directory contains only other directories.
- `is_accessible(path)`: Checks if a path is accessible.
- `is_empty_directory(path: str) -> bool`: Checks if a directory is empty.

## Classes

### Path

Represents a path in the filesystem and provides various utility methods to interact with it.

#### Methods

- `exists() -> bool`: Checks if the path exists.
- `is_file() -> bool`: Checks if the path is a file.
- `is_directory() -> bool`: Checks if the path is a directory.
- `create_directory()`: Creates a directory at the path.
- `list_files() -> list`: Lists all files in the directory.
- `list_subdirectories() -> list`: Lists all subdirectories in the directory.
- `get_size() -> Optional[int]`: Gets the size of a file in bytes.
- `rename(new_path)`: Renames the path to a new path.

### File Operations

- `copy(orloc: str, newloc: str)`: Copies a file from `orloc` to `newloc`.
- `move(orloc: str, newloc: str)`: Moves a file from `orloc` to `newloc`.
- `rename(ornam: str, newnam: str) -> bool`: Renames a file from `ornam` to `newnam`, returning `True` on success and `False` on failure.

## Usage

### Setting Working Directory
```python
from aplustools import environment as env

env.set_working_dir_to_main_script_location()
env.change_working_dir_to_script_location()
env.change_working_dir_to_temp_folder()
env.change_working_dir_to_userprof_folder("Desktop")
```

### Path Related Operations
```python
from aplustools.environment import absolute_path, remv, contains_only_directories, is_accessible, is_empty_directory, Path, copy, move, rename
import os

script_path = absolute_path("./")

remv("./folder")
remv("./file.file")

if (contains_only_directories("./folder2") or is_empty_directory("./folder2")) and is_accessible("./folder2"):
    os.rmdir("./folder2")

my_folder = Path("./folder")
if not my_folder.exists():
    my_folder.create_directory()

copy("./file2.file", "./folder")
if rename("./folder/file2.file", "./folder/file.file") == True:
    move("./folder/file.file", "./")
```