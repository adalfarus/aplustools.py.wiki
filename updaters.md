The `updaters` module, facilitates updating a software project hosted on 3rd party websites by fetching the latest release version from them and updating the local version accordingly. This module provides an organized way to handle software updates seamlessly.

## Classes and Functions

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
           host: str="localhost", port: int=5000) -> Union[Tuple[bool, None, int], Tuple[bool, Exception, int]]:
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
from gitupdater import gitupdater

# Create a gitupdater object
updater = gitupdater()

# Get the latest version of the software from GitHub
latest_version = updater.get_latest_version(author="username", repo_name="repository")

# Receive update status
update_status = updater.receive_update_status()

# Initiate the update process
update_result = updater.update(path="/path/to/software", zip_path="/path/to/zip", version="1.0.0", author="username", repo_name="repository")
```