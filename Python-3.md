* Reload module: `importlib.reload(module)`


* merging lists: (python > 3.5)
```
l1 = [1, 2, 3]
l2 = [4, 5, 6]

joinedList = [*l1, *l2]
joinedList

>>> [1, 2, 3, 4, 5, 6]
```

* merging dicts: (python > 3.5)
```
# Notice b's value
da = {"a":1, "b":2}
db = {"b":3, "d":0}

mergeed = {**da, **db}
mergeed

>>> {'a': 1, 'b': 3, 'd': 0}
```