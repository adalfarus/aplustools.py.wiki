# set working dir to ...
```python
from aplustools import environment as env

env.set_working_dir_to_main_script_location()
env.change_working_dir_to_script_location()
env.change_working_dir_to_temp_folder()
env.change_working_dir_to_userprof_folder("Desktop")
```
# Path related things
```python
from aplustools.environment import absolute_path, remv, contains_only_directories, is_accessible, is_empty_directory, Path, copy, move, rename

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