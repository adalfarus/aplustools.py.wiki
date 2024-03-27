It looks like you've made significant changes to the `aplustools` package, particularly in the way the modules are imported and organized. Your documentation should reflect these updates. Here's a refreshed version of the documentation to align with the changes in version 1.4.7:

---

# Welcome to the aplustools wiki!

Please note that the information here corresponds to the latest commit of the repository, not necessarily the latest release. For the most recent patches, follow the cloning and manual installation instructions in the README.md. This documentation is current as of version 1.4.7.

## Module Imports and Lazy Loading

Since `aplustools` version 0.1.4.2, several key modules are imported in `__init__.py` using a lazy loading approach. This section outlines the structure and usage.

### Core Modules

These modules are directly accessible through the `aplustools` namespace after importing `aplustools`:

- **IO Module (`io`)**: Utilities related to input/output operations.
- **Data Module (`data`)**: Tools for data manipulation and processing.
- **Utils Module (`utils`)**: General utilities and helper functions.
- **Web Module (`web`)**: Tools for web interactions and HTTP operations.
- **Package Module (`package`)**: Utilities related to package management and dependencies.

### Usage Example

Here's how you can access these modules:

```python
import aplustools

# Access lazy-loaded modules
io_instance = aplustools.io.SomeClass()
data_instance = aplustools.data.SomeClass()
utils_instance = aplustools.utils.SomeClass()
web_instance = aplustools.web.SomeClass()
package_instance = aplustools.package.SomeClass()
```

Note: Each module includes a `local_test` function, which provides module-specific test cases, often illustrated in the wiki.

## Dynamically Added Functions

The package dynamically adds exports from `_direct_functions`, which includes functions and utilities that can be used directly:

```python
from aplustools import some_direct_function

# Use direct functions
result = some_direct_function()
```

The `__all__` attribute is defined to limit what gets imported with `from aplustools import *`. It's dynamically extended with attributes from `_direct_functions`.
