ref : [white hat](https://ex.whitehat.academy/)

# Python

```py
>>> print("hello world)
>>> greeting = "hello world"
>>> print(greeting)
```

Manipulate strings

```py
>>> "aasdsad" + "dsadasd"
'aasdsaddsadasd'
>>> len('dasdasdsdsadsadsafasvcv')
23
```

Access characters in strings

```py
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

```py
>>> diet = "eggs, spam, pop rocks, cheese"
>>> groceries = diet.split(", ")
>>> print(groceries)
['eggs', 'spam', 'pop rocks', 'cheese']
```

Reaching inside lists

```py
>>> groceries[0:2]
['eggs', 'spam']
```

Sorting and copying lists

```py
>>> todo = groceries
>>> todo.sort()
>>> print(todo)
['cheese', 'eggs', 'pop rocks', 'spam']
>>> todo = groceries[:]
>>> print(todo)
['cheese', 'eggs', 'pop rocks', 'spam']
```

Nested lists

```py
>>> board = [['x','',''],['','o',''],['','','x']]
>>> board[1][1]
'o'
>>> board[2][2]
'x'
```

# Bash

```sh
-- Show the current working directory
$ pwd
/

-- List files and directories
root:/$ ls -a
.   .dockerenv  bin   dev  home  lib64  mnt  proc  run   srv  tmp  var
..  .secret     boot  etc  lib   media  opt  root  sbin  sys  usr
root:/$ ls .secret/
file1  file2

-- Change directories
root:/$ cd .secret/
root:/.secret$

-- View the contents of a file
root:/.secret$ cat file1
hello!

-- Create and delete files
root:/.secret$ touch file3
root:/.secret$ ls
file1  file2  file3
root:/.secret$ rm file2
root:/.secret$ ls
file1  file3

-- Display text and write to files
root:/.secret$ ls
file1  file3
root:/.secret$ echo hi
hi
root:/.secret$ echo hi >  file3
root:/.secret$ ls
file1  file3
root:/.secret$ cat file3
hi

-- Viewing files and folders
root:/$ ls -a
.   .dockerenv  boot  etc      folder2  lib    media  opt   root  sbin  sys  usr
..  bin         dev   folder1  home     lib64  mnt    proc  run   srv   tmp  var
root:/$ cd folder1
root:/folder1$ ls
root:/folder1$ pwd
/folder1
root:/folder1$

-- Changing paths
root:/folder1$ cd ../../..
root:/$ ls
bin   dev  folder1  home  lib64  mnt  proc  run   srv  tmp  var
boot  etc  folder2  lib   media  opt  root  sbin  sys  usr
root:/$ cd folder1
root:/folder1$ ls
root:/folder1$ cd ../folder2/
root:/folder2$ ls
file1  file2  file3  file4

-- Viewing file information
root:/$ ls -al
total 80
drwxr-xr-x   1 root root 4096 Nov 22 14:19 .
drwxr-xr-x   1 root root 4096 Nov 22 14:19 ..
-rwxr-xr-x   1 root root    0 Nov 22 14:19 .dockerenv
drwxr-xr-x   2 root root 4096 Oct  9 00:00 bin
drwxr-xr-x   2 root root 4096 Jul 13 13:04 boot
drwxr-xr-x   5 root root  360 Nov 22 14:19 dev
...

-- Searching file contents
root:/folder2$ ls -a
.  ..  file1  file2  file3  file4
root:/folder2$ grep content *
file3:This file actually has some content in it

-- Tab completion and command history
root:/$ cd folder
folder1/ folder2/
root:/$ cd folder2

-- Preview a file
root:/$ ls
archives  boot  etc   lib    media  opt   root  sbin  sys  usr
bin       dev   home  lib64  mnt    proc  run   srv   tmp  var
root:/$ cat archives/file1
Here is one line of text.
This is another one.
THIS ONE IS LOUD!
This line doesn't use the same 'O' word.
Another one.
And another.
And another...
And another......
And another.........
And another............
This is the last one.
root:/$
root:/$ head archives/file1
Here is one line of text.
This is another one.
THIS ONE IS LOUD!
This line doesn't use the same 'O' word.
Another one.

-- Searching for text in a file
root:/$ grep one archives/file1
Here is one line of text.
This is another one.
Another one.
This is the last one.
root:/$ grep -i one archives/file1
Here is one line of text.
This is another one.
THIS ONE IS LOUD!
Another one.
This is the last one.
root:/$

-- Making new folders and combining commands
root:/$ mkdir posts
root:/$ ls
archives  boot  etc   lib    media  opt    proc  run   srv  tmp  var
bin       dev   home  lib64  mnt    posts  root  sbin  sys  usr
root:/$ ls | grep posts
posts
root:/$ ls | grep notreal

-- Copying and moving files
root:/$ cp archives/file1 posts/file1
root:/$ cat posts/file1
Here is one line of text.
This is another one.
THIS ONE IS LOUD!
This line doesn't use the same 'O' word.
Another one.
And another.
And another...
And another......
And another.........
And another............
This is the last one.
root:/$ mv archives/file1 posts/file2
root:/$ cat posts/file2

-- Download and run Nano
$ apt-get install nano
$ nano

-- Writing to a new file
$ nano
# control+o control+x

-- Editing an existing file
$ nano hi.txt
# control+k 'cut' > control+u 'uncut'

-- Leaving Nano without saving
# control+x

-- Find and replace
# control+\

-- Inserting text from another file
# control+R

-- Navigating and searching for text
# control+N and control+P to move to the next line or the previous line
# control+V and control+Y to move down or up by a full screen's worth of text
# control+space to move forward one word at a time

-- Copying and pasting
# control+^ control+space

-- Create a script
# create script
# #!/bin/bash
# #!/usr/bin/python
# run sh script.sh

-- Make a script executable
root:/$ chmod +x script.sh
root:/$ ls -l script.sh
-rwxr-xr-x 1 root root 31 Nov 22 15:18 script.sh
root:/$ ./script.sh
hello world

-- Modify the PATH
root:/$ pwd
/
root:/$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
root:/$ export PATH="$PATH:/"
root:/$ ls
bin   dev  home  lib64  mnt  proc  run   script.sh  sys  usr
boot  etc  lib   media  opt  root  sbin  srv        tmp  var
root:/$ script.sh
hello world

-- Variables
#!/bin/bash
myvar="universe"
echo "hello $myvar"

-- Loops
#!/bin/bash
myvar="universe"
for i in {1..5}
do 
  echo "hello $myvar"




```
