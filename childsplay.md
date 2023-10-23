The `childsplay` module, aims to simplify and bring consistency to Python's standard classes. It provides a mechanism to replace built-in data types with enhanced versions defined in the `adultswork` module. This module is experimental and primarily intended for learning purposes. It is **strongly advised not to use this module in production environments**.

## Classes

### ExperimentalError

A warning class to indicate that the module is still in experimental stage.

### ImportClass

`ImportClass` facilitates the import of enhanced versions of standard classes from the `adultswork` module.

#### Methods

- `str_import()`: Overwrites the built-in `str` class with `aw.EnhancedString`.
- `dict_import()`: Overwrites the built-in `dict` class with `aw.EnhancedDict`.
- `list_import()`: Overwrites the built-in `list` class with `aw.EnhancedList`.
- `int_import()`: Overwrites the built-in `int` class with `aw.EnhancedInteger`.
- `float_import()`: Overwrites the built-in `float` class with `aw.EnhancedFloat`.
- `set_import()`: Overwrites the built-in `set` class with `aw.EnhancedSet`.
- `file_import()`: Imports `aw.EnhancedFile`.
- `datetime_import()`: Imports `aw.EnhancedDateTime`.
- `tuple_import()`: Overwrites the built-in `tuple` class with `aw.EnhancedTuple`.
- `import_all()`: Overwrites all built-in classes with the corresponding enhanced versions from `adultswork`.

#### Parameters

- `hard (bool)`: Determines whether to overwrite the built-in classes in a hard manner (default is `False`).

## Usage

**Warning:** The usage of `ImportClass` is experimental and can alter the behavior of your Python runtime. It is **not recommended for production use**.

```python
from aplustools.childsplay import ImportClass

# Create an instance of ImportClass
importer = ImportClass()

# Overwrite single built-in with the enhanced version
importer.str_import()

# Overwrite all built-ins with the enhanced versions
importer.import_all()

# Create an instance of ImportClass with hard import
hard_importer = ImportClass(hard=True)

# Overwrite the str in built-ins with the enhanced version
hard_importer.str_import()

# Overwrite all built-ins in built-ins with the enhanced versions
hard_importer.import_all()
```

In the provided examples, `ImportClass` is utilized to overwrite built-in classes with enhanced versions from the `adultswork` module. The `hard` parameter dictates whether the built-ins are overwritten in a hard manner. Overwriting built-in classes can significantly alter the behavior of the Python runtime and is not recommended outside of a learning context.