The `adultswork` module, is designed to extend Python's standard classes by introducing enhanced versions that offer additional functionality for ease of use. **This module is experimental and should be used with caution**.

## Classes and Methods

### EnhancedString

- `remove(substring: str) -> str`: Removes a specified substring from the string.
- `insert(substring)`: Method stub. To be implemented.

### EnhancedDict

- `add_item(key, value)`: Adds a new item to the dictionary.
- `add(dic: dict)`: Merges another dictionary into the current dictionary.
- `insert(key_or_dict, value=None)`: Adds a new item or merges another dictionary, depending on the input.

### EnhancedList

- `remove_duplicates()`: Removes duplicate items from the list.

### EnhancedInteger

- `to_binary() -> str`: Converts the integer to a binary string.
- `to_hex() -> str`: Converts the integer to a hexadecimal string.

### EnhancedFloat

- `to_string(decimal_places: int) -> str`: Converts the float to a string with a specified number of decimal places.

### EnhancedSet

- `power_set()`: Generates the power set of the current set.

### EnhancedFile

- `__init__(file_name, mode)`: Initializes a new instance of the file object.
- `write_list(items)`: Writes a list of items to the file.
- `read_list()`: Reads items from the file into a list.

### EnhancedDateTime

- `add_days(days)`: Adds a specified number of days to the datetime object.
- `subtract_days(days)`: Subtracts a specified number of days from the datetime object.
- `to_string(format: str)`: Formats the datetime object as a string.

### EnhancedTuple

- `count_occurrences(value)`: Counts occurrences of a specified value in the tuple.
- `index_of(value)`: Returns the index of a specified value in the tuple.

## Usage Examples

```python
from aplustools.adultswork import EnhancedString, EnhancedDict, EnhancedList, EnhancedInteger, EnhancedFloat, EnhancedSet, EnhancedFile, EnhancedDateTime, EnhancedTuple

# EnhancedString
string = EnhancedString("Hello beautiful world!")
print(string.remove("beautiful"))  # Output: "Hello  world!"

# EnhancedDict
dict = EnhancedDict({0: "Hello", 1: "world"})
dict2 = {1: "dark", 2: "world!"}
print(dict + dict2)  # Output: {0: "Hello", 1: "dark", 2: "world!"}

# EnhancedList
list = EnhancedList([0, 1, 0, 2, 3, 1])
list.remove_duplicates()
print(list)  # Output: [0, 1, 2, 3]

# EnhancedInteger
integer = EnhancedInteger(7)
print(integer.to_binary(), integer.to_hex())  # Output: "111" "7"

# EnhancedFloat
floating_point = EnhancedFloat(7.2)
print(floating_point.to_string(2))  # Output: "7.20"

# EnhancedSet
boring_set = EnhancedSet({"hell", "no"})
print(boring_set.power_set())  # Output: All possible subsets

# EnhancedFile
with EnhancedFile("./test.txt", "r") as f:
    print(f.read_list())  # Output: List of lines from test.txt

# EnhancedDateTime
time = EnhancedDateTime.now()
print(time.add_days(7).to_string("%Y-%m-%d"))  # Output: Date 7 days from now

# EnhancedTuple
tup = EnhancedTuple((1, 1, 3, 4, 1, 2))
print(tup.count_occurrences(1), tup.index_of(2))  # Output: 3 5
```