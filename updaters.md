The `updaters` module, facilitates updating a software project hosted on 3rd party websites by fetching the latest release version from them and updating the local version accordingly. This module provides an organized way to handle software updates seamlessly.

## Classes and Functions

### `vNum` Class

The `vNum` class makes it easy to compare version numbers, with regular math operations, like >, <, ==, etc. trough dunder methods that wraps the from packaging.version module. In all of the math operations, passing a regular string, as the second version number, is valid.

#### `__init__` Method

```python
def __init__(self, number: str):
```

- `number` (str): Specifies the version number of the instance.

### `gitupdater` Class

The `gitupdater` class facilitates updating a software project hosted on a GitHub repository by fetching the latest release version from the repository and updating the local version accordingly. This module provides an organized way to handle software updates seamlessly. It is the primary component in this module (for now, Jenkins and other 3rd party websites will be added in the future) that handles software update operations.

#### `__init__` Method

```python
def __init__(self, version: str="exe"):
```

- `version` (str): Specifies the version type of the updater executable files. Defaults to "exe".

#### `get_latest_version` Method

```python
def get_latest_version(self, author: str, repo_name: str) -> Union[Tuple[None, None], Tuple[str, str]]:
```

Fetches the latest version of the software from the specified GitHub repository.

- `author` (str): The GitHub username of the repository owner.
- `repo_name` (str): The name of the repository on GitHub.

Returns a tuple containing two version strings, or a tuple of None, None in case of an error.

#### `compare_release_numbers` Method

```python
def compare_release_numbers(self, release_version: str, release_version_2: str) -> Optional[str]:
```

Compares two release number strings.

- `release_version` (str): A version string e.g. `1.0.0`.
- `release_version_2` (str): Another version string e.g. `1.2.0`.

Returns the bigger version string, or a None, if both are equal. In the given examples it would give back `1.2.0`.

#### `compare_release_numbers_diff` Method

```python
def compare_release_numbers_diff(self, release_version: str, release_version_2: str, join: Optional[bool]=True) -> Union[str, List[int]]:
```

Compares two release number strings.

- `release_version` (str): A version string e.g. `1.0.0`.
- `release_version_2` (str): Another version string, that is preferribly bigger, so you don't end up with negative results e.g. `1.2.0`.
- `join` (bool): A boolean that controls, if the number list should be joined with dots, to form a version string.

Returns the difference in the version. In the given examples it would give back either `0.2.0` if join is true, otherwise `[0, 2, 0]`.

#### `receive_update_status` Method

```python
def receive_update_status(self, host: str='localhost', port: int=5000) -> UpdateStatusGenerator:
```

Receives update status from a socket connection.

- `host` (str): Hostname to connect to. Defaults to 'localhost'.
- `port` (int): Port number to connect to. Defaults to 5000.

Returns a generator yielding progress values and a success status.

#### `update` Method

```python
def update(self, path: str, zip_path: str, version: str, author: str, 
           repo_name: str, gui_toggle: bool=False, cmd_toggle: bool=False, 
           host: str="localhost", port: int=5000, non_blocking: Optional[bool]=False
) -> Union[Tuple[bool, None, int], Tuple[bool, Exception, int]]:
```

Initiates the update process by executing the appropriate updater script (exe or py) based on the version, GUI, and CMD toggles.

- `path` (str): The path to the software.
- `zip_path` (str): The path to the ZIP file containing the update.
- `version` (str): The version of the software.
- `author` (str): The GitHub username of the repository owner.
- `repo_name` (str): The name of the repository on GitHub.
- `gui_toggle` (bool): If True, executes the GUI version of the updater. Defaults to False.
- `cmd_toggle` (bool): If True, executes the CMD version of the updater. Defaults to False.
- `host` (str): Hostname for the socket connection. Defaults to 'localhost'.
- `port` (int): Port number for the socket connection. Defaults to 5000.

Returns a tuple containing a success flag, an exception object (if any), and the return code of the subprocess.

### `get_temp` Function

```python
def get_temp():
```

Returns the path to the temporary directory on the system.

## Usage Examples

```python
from aplustools.updaters import gitupdater
import threading

# Create a gitupdater object
updater = gitupdater("exe")

# Get the latest version of the software from GitHub
latest_version_tuple = updater.get_latest_version(author="username", repo_name="repository")

# Define the arguments for the update method
update_args = 

# Initiate the update process
_, _, update_result = updater.update(path="/path/to/software", zip_path="/path/to/zip", version="1.0.0", author="username", repo_name="repository", non_blocking=True)

# Receive update status
update_status = updater.receive_update_status()
for i in update_status:
    print(i)
```
# Preparing Your Release

1. **Compile Your Project**:
   - Ensure your program is compiled and ready for distribution.

2. **Create a Zip Archive**:
   - Package the compiled program into a zip archive for easy distribution.

3. **Naming Conventions**:
   - Your release and/or tag should follow this naming convention: `v[version_number]`. For instance, the first release could be tagged as `v1.0.0`.
   - It's important to note that the version number should be a number. Any non-integer values like 1.a12 are not valid, when using the included version comparison functions.

4. **Prepare the Zip Archive**:
   - The zip archive should be named following this pattern: `[shortform_of_platform_in_lowercase]-[version_number_without_the_v].zip`. For instance, a release for Windows version 1.0.0 would be named `win-1.0.0.zip`.

# Configuring GitHub Repository

1. **Repository Visibility**:
   - Your GitHub repository needs to be public for this process to work. However, if you wish to keep your source code private, you can create a separate repository solely for the compiled program and the releases.

2. **Creating a New Release**:
   - Navigate to the 'Releases' tab on your GitHub repository page.
   - Click on 'Draft a new release'.
   - Fill out the Tag version, Release title, and description fields in accordance with the naming conventions and details of the release.
   - Attach the prepared zip archive by dragging and dropping or selecting it from your machine.
   - Click on 'Publish release' to make the release publicly available.