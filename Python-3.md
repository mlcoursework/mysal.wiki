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

* Print and overwrite rows in Python 3

```
values = range(0, 100)
for i in values:
    print ("\rComplete: ", i, "%", end="")
print ("\rComplete: 100%")
```


[source](https://stackoverflow.com/questions/11018188/python-print-using-carriage-return-and-comma-not-working).


and for notebooks specifically: [link](https://stackoverflow.com/a/45441505)


---

sort list by key: ```list.sort(key = len, reverse=True)```


---

Get current week of the year:

`datetime.date.today().isocalendar()[1]`


***

`set()` is useful when you want to keep track what items you've already seen, but don't care about the counts or the order (for example, [this code exercise](https://www.codewars.com/kata/54d81488b981293527000c8f/solutions/python)). 
```
seen = set()
seen.add(5)
print(seen)
==> {5}
seen.add(5)
print(seen)
==> {5}      ## note 5 isn't added again
seen.add(3)
print(seen)
==> {3,5}

```

***
