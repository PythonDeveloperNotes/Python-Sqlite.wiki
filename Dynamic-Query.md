```python
import sqlite3

def searchInTable(myDB, myTable, columnNameToDisplay, columnNameWhereToSearch, myString):
    conn = sqlite3.connect(myDB)
    cur = conn.cursor()

    query = "SELECT {f1} FROM {tn} WHERE {f2} =?".format(f1=columnNameToDisplay, tn=myTable, f2=columnNameWhereToSearch)
    searchValue = (myString,)
    data = cur.execute(query, searchValue)

    for row in data:
        result = row[0]

    return result
```

## References:
1. https://stackoverflow.com/questions/37404048/how-do-you-cleanly-pass-column-names-into-cursor-python-sqlite/37404419
1. https://www.kite.com/python/answers/how-to-bind-variables-to-a-sql-query-in-sqlite3-in-python
1. https://stackoverflow.com/questions/10195139/how-to-retrieve-sql-result-column-value-using-column-name-in-python
1. https://stackoverflow.com/questions/34943790/python3-trying-to-execute-sql-query-with-dynamic-column-names