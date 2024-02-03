Welcome to the aplustools wiki! Please remember, that any info posted here is for the latest commit of the repository, not the latest release. If you want the latest patches, follow the cloning and manual installation instructions in the README.md.
(Currently up-to-date for version 0.1.3.9)

## Module Imports

Here are the sub-modules imported in `__init__.py` of the `aplustools` module:

1. **Updaters Module (`updaters`)**:
   - This module contains functionality related to updating resources or data within the `aplustools` package or its dependencies.

2. **Logs Module (`logs`)**:
   - Originally named `logging`, it was renamed to `logs` to avoid a naming conflict with `urllib`.
   - This module contains logging utilities for tracking events, errors, or other significant occurrences within the `aplustools` package.

3. **Environment Module (`environment`)**:
   - This module provides utilities for interacting with or managing the system environment, such as working directories, paths, and environment variables.

4. **Database Module (`database`)**:
   - This module contains tools and utilities for interacting with databases, performing queries, and managing data.

5. **System Module (`system`)**:
   - This module contains tools to get system information, such as theme, version and more.

6. **WebTools Module (`webtools`)**:
   - This module provides various tools and utilities for interacting with web resources, APIs, or performing HTTP requests and responses.

7. **ImageTools Module (`imagetools`)**:
   - This module contains tools and utilities for processing, analyzing, or manipulating images.

## Usage

With these imports in `__init__.py`, you can access these sub-modules directly through the `aplustools` namespace once you import `aplustools`. For example:

```python
import aplustools

# Access sub-modules
updater_instance = aplustools.updaters.SomeClass()
log_instance = aplustools.logs.SomeClass()
environment_instance = aplustools.environment.SomeClass()
database_instance = aplustools.database.SomeClass()
system_instance = aplustools.system.SomeClass()
webtools_instance = aplustools.webtools.SomeClass()
imagetools_instance = aplustools.imagetools.SomeClass()
```

Others, like adultswork or childsplay will have to be imported specifically, like this:

```python
from aplustools import adultswork
import aplustools.childsplay as csp

# Access sub-modules
enhancedStringInstance = adultswork.EnhancedString("Hello")
importer = csp.ImportClass()
```

Note: Each module has a function called local_test, this just tests the module. The test cases are often the examples on the wiki.