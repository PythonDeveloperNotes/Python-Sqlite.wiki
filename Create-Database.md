### Create a connection to a database that resides in the memory

```python
import sqlite3

conn = sqlite3.connect(':memory:')
print(sqlite3.version)
```
>2.6.0