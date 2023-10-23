Makes database interactions as easy as regular python.
# DBManager
```python
from aplustools.database import DBManager

my_db = DBManager("./my_db.db")

my_db.create_table("my_table", ["column1", "column2", "column3"])
my_db.update_info(["info1", "info3"], "my_table", ["column1", "column2"])

print(my_db.get_info("my_table", ["column3"]))
my_db.close()
```