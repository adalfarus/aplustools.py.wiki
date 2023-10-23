!EXPERIMENTAL!
Makes native python classes better, by introducing new enhanced classes, which inherit the base class and add functionality.

# EnhancedString
```python
from aplustools.adultswork import EnhancedString

string = EnhancedString("Hello beautiful world!")
print(string.remove("beautiful")
```
# EnhancedDict
```python
from aplustools.adultswork import EnhancedDict

dict = EnhancedDict({0: "Hello", 1: "world"})
dict2 = {1: "dark", 2: "world!"}
print(dict + dict2)
```
# EnhancedList
```python
from aplustools.adultswork import EnhancedList

list = EnhancedList([0, 1, 0, 2, 3, 1])
list.remove_duplicates()
print(list)
```
# EnhancedInteger
```python
from aplustools.adultswork import EnhancedInteger

integer = EnhancedInteger(7)
integer_binary = integer.to_binary()
integer_hex = integer.to_hex()
print(integer_binary, integer_hex)
```
# EnhancedFloat
```python
from aplustools.adultswork import EnhancedFloat

floating_point = EnhancedFloat(7.2)
print(floating_point.to_string())
```
# EnhancedSet
```python
from aplustools.adultswork import EnhancedSet

boring_set = EnhancedSet(set("hell", "no"))
POWER_set = boring_set.power_set()
print(POWER_set) # All possible sets from the base set
```
# EnhancedFile
```python
from aplustools.adultswork import EnhancedFile

with EnhancedFile("./test.txt") as f:
    print(f.read_list())
```
# EnhancedDateTime
```python
from aplustools.adultswork import EnhancedDateTime
from datetime import datatime

time = EnhancedDateTime()

time.add_days(7)
time.subtract_days(2)

print(time.to_string())
```
# EnhancedTuple
```python
from aplustools.adultswork import EnhancedTuple

tup = EnhancedTuple(1, 1, 3, 4, 1, 2)

print(tup.count_occurrences(1), tup.index_of(2))
```