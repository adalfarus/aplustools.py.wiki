!EXPERIMENTAL!
Makes native python classes better, by introducing new enhanced classes, which inherit the base class and add functionality.

# EnhancedString
```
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