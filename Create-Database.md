### Create a database connection to a SQLite database

```python
import sqlite3

conn1 = sqlite3.connect('zhamri.sqlite')
conn2 = sqlite3.connect('car.db')
print("Opened database successfully") 
```

### Create a connection to a database that resides in the memory

```python
import sqlite3

conn = sqlite3.connect(':memory:')
print(sqlite3.version)
```
>2.6.0

## References:
1. https://www.sqlitetutorial.net/sqlite-python/creating-database/