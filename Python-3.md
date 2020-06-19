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

useful: `isdigit()`, `isalpha()`, `isinstance()`

```
a = "9"
b = "b"

a.isdigit() # True
b.isalpha() # True

# isinstance is also useful
isinstance(a, str) # True 

# Can check if an object is an instance of one of several things:
c = 0.2
isinstance(c, (int, float))

# can also use with user defined classes.
class Employee():
  def __init__(self, name):
    self.name = name

david = Employee(name="David")

isinstance(david, Employee) # True
```

***

`ord()` and the inverse `chr()`:

```
ord("a")   # 97
ord("A")   # 65

chr(97)    # "a"
chr(65)    # "A"
```

***

Remove punctuation

```
import string

s = "hello world!"

s1 = s.translate(str.maketrans('', '', string.punctuation))

print(s1) >>> "hello world"
```

Remove specific characters:
```
s = "Hello -_ world!"
s.translate(None, "-_l") >>> 'Heo  word!'
```

Translate with dict:
```
s = "some string"
d = {"a":"à", "e":"è"} 
t = str.maketrans(d)
s.translate(t)

>>> 'somè string'
```
***

Difference between `continue` and `pass` in a for loop in python: ([source](https://stackoverflow.com/a/9484008))<br>
`pass` simply does nothing, while `continue` goes on with the next loop iteration. 

```
a = [0, 1, 2]
>>> for element in a:
...     if not element:
...         pass
...     print element
... 
0
1
2
>>> for element in a:
...     if not element:
...         continue
...     print element
... 
1
2
```

***

### add vs update in set operations in python

[stackoverflow link](https://stackoverflow.com/a/28845328)

> `set.add()` adds an individual element to the set.
> In case of `set.update()`, you can pass multiple iterables to it and it will iterate all iterables and will include the individual elements in the set. Remember: It can accept only iterables. 




```
a = set()   

a.add(1)  ## OK
a.update([1]) ## OK
a.update([1,2]) ## OK


a.add([1,2]) ## NOT OK
a.update(1) ## NOT OK
```

***

If we want to only take elements from one list that correspond to a `True` in another list (used in my solution [here](https://www.codewars.com/kata/550f22f4d758534c1100025a)), there are a few options:

```
a = list("ball")
b = [1,0,1,0]
c = list(zip(a,b))
[x[0] for x in c if x[1]==1]
```

or: [itertools.compress](https://docs.python.org/3/library/itertools.html#itertools.compress)

```
print(list(itertools.compress(a, b)))
>>['b', 'l']
```

or:

```
a = [c for x,c in enumerate("ball") if b[x] == 1]
```

I also multiplied arrays in numpy and then took elements which are != 0.

***

### useful bumpy stuff
- `numpy.nonzero` [link](https://numpy.org/devdocs/reference/generated/numpy.nonzero.html)


***

Regex stuff: ([source](https://stackoverflow.com/a/51561220))

```
re.sub(r'[^a-zA-Z ]', '', 'Lol !this *is* a3 -test\t12378')
>>> 'Lol this is a test'
```

Explanation: The first argument r'[^a-z]' is the pattern that captures what will removed (here, by replacing it by an empty string ''). The square brackets are used to denote a category (the pattern will match anything in this category), the ^ is a "not" operator and the a-z denotes all the small caps alphabetiv characters. More information here:


- Limit the length of a string

e.g: You want to test whether a string is composed of between 1 and 10 letters from A to Z. [source](https://www.oreilly.com/library/view/regular-expressions-cookbook/9781449327453/ch04s09.html)

`^[A-Z]{1,10}$`

codewars exercise: [link](https://www.codewars.com/kata/56a3f08aa9a6cc9b75000023/solutions/python)


***

`Itertools.zip_longest()`

```  
from itertools import zip_longest 
x =[1, 2, 3, 4, 5, 6, 7] 
y =[8, 9, 10] 
z = list(zip_longest(x, y)) 
>>> [(1, 8), (2, 9), (3, 10), (4, None), (5, None), (6, None), (7, None)]
```


***

#### List comprehension with Enumerate

e.g. reverse every second word in a sentence

```
words = sentence.split()
return " ".join([x[::-1] if n%2==1 else x for n,x in enumerate(words)]) 
```
