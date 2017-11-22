ref : [white hat](https://ex.whitehat.academy/)

# Python

```python
>>> print("hello world)
>>> greeting = "hello world"
>>> print(greeting)
```

Manipulate strings

```
>>> "aasdsad" + "dsadasd"
'aasdsaddsadasd'
>>> len('dasdasdsdsadsadsafasvcv')
23
```

Access characters in strings

```
>>> "hello"[1]
'e'
>>> greeting = "hello, world"
>>> greeting[7:12]
'world'
>>> p1 = "bazinga"
>>> p1[2:]
'zinga'
>>> p1[2:5]
'zin'
>>> p1[2:6]
'zing'
```
Find strings in string

```py
>>> mak = "Yes hey"
>>> mak.upper()
'YES HEY'

>>> phrase = "the surprise is in here somewhere"
>>> phrase.find("surprise")
4
```
Replace string in strings

```py
>>> story = "I'm telling the truth; he spoke nothing but the truth!"
>>> story.replace("the truth","lies")
"I'm telling lies; he spoke nothing but lies!"
>>> story.replace("e","3")
"I'm t3lling th3 truth; h3 spok3 nothing but th3 truth!"
>>> ex = "excellent"
>>> ex.replace("e","3")
'3xc3ll3nt'
```
Working with numbers

```py
>>> 2+2
4
>>> str(2+2)
'4'
```

Creating list

```py
>>> colors = ["red","green","burnt sienna","blue"]
>>> mixed_list = ["one",2,3.0]
>>> print(mixed_list)
['one', 2, 3.0]
>>>
>>> print(scores)
[10, -2, 5]
>>>
```

Modifying lists

```py
>>> animals = []
>>> animals.append("liger")
>>> print(animals)
['liger']
>>> animals.remove("liger")
>>> print(animals)
[]
```

Creating lists from string

```
>>> diet = "eggs, spam, pop rocks, cheese"
>>> groceries = diet.split(", ")
>>> print(groceries)
['eggs', 'spam', 'pop rocks', 'cheese']
```
