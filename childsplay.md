!EXPERIMENTAL! !DESTROYS YOUR PYTHON RUNTIME NEVER USE IN PRODUCTION! Aims to make python standard classes easier and more consistent.
# ImportClass
```python
from aplustools.childsplay import ImportClass

importer = ImportClass()
importer.str_import() # Overwrite single build-in with the enhanced version
importer.import_all() # Overwrite all build-ins with the enhanced versions

hard_importer = ImportClass(hard=True)
hard_importer.str_import() # Overwrite the str in build-ins with the enhanced version
hard_importer.import_all() # Overwrite all build-ins in build-ins with the enhanced versions
```