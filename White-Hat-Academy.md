ref : [white hat](https://ex.whitehat.academy/)

# White Hat Academy

## Python

```py
>>> print("hello world)
>>> greeting = "hello world"
>>> print(greeting)
```

### Manipulate strings

```py
>>> "aasdsad" + "dsadasd"
'aasdsaddsadasd'
>>> len('dasdasdsdsadsadsafasvcv')
23
```

### Access characters in strings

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
### Find strings in string

```py
>>> mak = "Yes hey"
>>> mak.upper()
'YES HEY'

>>> phrase = "the surprise is in here somewhere"
>>> phrase.find("surprise")
4
```
### Replace string in strings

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
### Working with numbers

```py
>>> 2+2
4
>>> str(2+2)
'4'
```

### Creating list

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

### Modifying lists

```py
>>> animals = []
>>> animals.append("liger")
>>> print(animals)
['liger']
>>> animals.remove("liger")
>>> print(animals)
[]
```

### Creating lists from string

```py
>>> diet = "eggs, spam, pop rocks, cheese"
>>> groceries = diet.split(", ")
>>> print(groceries)
['eggs', 'spam', 'pop rocks', 'cheese']
```

### Reaching inside lists

```py
>>> groceries[0:2]
['eggs', 'spam']
```

### Sorting and copying lists

```py
>>> todo = groceries
>>> todo.sort()
>>> print(todo)
['cheese', 'eggs', 'pop rocks', 'spam']
>>> todo = groceries[:]
>>> print(todo)
['cheese', 'eggs', 'pop rocks', 'spam']
```

### Nested lists

```py
>>> board = [['x','',''],['','o',''],['','','x']]
>>> board[1][1]
'o'
>>> board[2][2]
'x'
```

## Bash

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
## Database

### Begin a MySQL session

```sh
MariaDB [(none)]> mysql
    -> ;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near 'mysql' at line 1
MariaDB [(none)]> exit
Bye
root:~$ mysql -u root
Logging to file '/root/sql.log'
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 48
Server version: 10.1.26-MariaDB-0+deb9u1 Debian 9.1

Copyright (c) 2000, 2017, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> show database;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near 'database' at line 1
MariaDB [(none)]>
```

### View databases and use a database

```sh
MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| practice           |
+--------------------+
4 rows in set (0.00 sec)

MariaDB [(none)]> use practice;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A
```

### View and select tables

```sh

Database changed
MariaDB [practice]> show tables;
+--------------------+
| Tables_in_practice |
+--------------------+
| customer           |
+--------------------+
1 row in set (0.00 sec)

MariaDB [practice]> selct *  from customer;
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MariaDB server version for the right syntax to use near 'selct *from customer' at line 1
MariaDB [practice]> select *  from customer;
+-------+------------+
| name  | joined     |
+-------+------------+
| Alice | 2015-04-01 |
| Bill  | 2012-12-31 |
| Ted   | 2012-12-31 |
+-------+------------+
3 rows in set (0.00 sec)

MariaDB [practice]>
```

### Select filtered data

```sh
MariaDB [practice]> select name from customer where joined = '2012-12-31';
+------+
| name |
+------+
| Bill |
| Ted  |
+------+
2 rows in set (0.00 sec)
```

### Add data to a table

```sh
MariaDB [practice]> insert into customer values('Alice','2010-01-01');
Query OK, 1 row affected (0.00 sec)

MariaDB [practice]>
```

## Security tools

### Metadata with ExifTool

#### Installing exiftool
```sh
root:/$ apt-get install exiftool -y
Reading package lists... Done
```

#### Reading metadata

```sh
root:/$ apt-get install curl -y
Reading package lists... Done

root:/$ curl https://s3.amazonaws.com/whitehatacademy/pic.jpg > img.jpg
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  2793  100  2793    0     0  60420      0 --:--:-- --:--:-- --:--:-- 60717
root:/$ exiftool img.jpg
ExifTool Version Number         : 10.40
File Name                       : img.jpg
Directory                       : .
File Size                       : 2.7 kB
File Modification Date/Time     : 2017:11:27 16:51:14+00:00
File Access Date/Time           : 2017:11:27 16:51:14+00:00
File Inode Change Date/Time     : 2017:11:27 16:51:14+00:00
File Permissions                : rw-r--r--
File Type                       : JPEG
File Type Extension             : jpg
MIME Type                       : image/jpeg
JFIF Version                    : 1.01
Exif Byte Order                 : Big-endian (Motorola, MM)
Orientation                     : Horizontal (normal)
X Resolution                    : 72
Y Resolution                    : 72
Resolution Unit                 : inches
Color Space                     : sRGB
Exif Image Width                : 72
Exif Image Height               : 48
Current IPTC Digest             : d41d8cd98f00b204e9800998ecf8427e
IPTC Digest                     : d41d8cd98f00b204e9800998ecf8427e
Image Width                     : 72
Image Height                    : 48
Encoding Process                : Progressive DCT, Huffman coding
Bits Per Sample                 : 8
Color Components                : 3
Y Cb Cr Sub Sampling            : YCbCr4:4:0 (1 2)
Image Size                      : 72x48
Megapixels                      : 0.003
root:/$
```

#### Modifying metadata

```sh
root:/$ exiftool -author='z3r0stack' img.jpg
    1 image files updated
root:/$ exiftool img.jpg
ExifTool Version Number         : 10.40
File Name                       : img.jpg
Directory                       : .
File Size                       : 5.5 kB
File Modification Date/Time     : 2017:11:27 16:52:46+00:00
File Access Date/Time           : 2017:11:27 16:52:46+00:00
File Inode Change Date/Time     : 2017:11:27 16:52:46+00:00
File Permissions                : rw-r--r--
File Type                       : JPEG
File Type Extension             : jpg
MIME Type                       : image/jpeg
JFIF Version                    : 1.01
Exif Byte Order                 : Big-endian (Motorola, MM)
Orientation                     : Horizontal (normal)
X Resolution                    : 72
Y Resolution                    : 72
Resolution Unit                 : inches
Color Space                     : sRGB
Exif Image Width                : 72
Exif Image Height               : 48
Current IPTC Digest             : d41d8cd98f00b204e9800998ecf8427e
IPTC Digest                     : d41d8cd98f00b204e9800998ecf8427e
XMP Toolkit                     : Image::ExifTool 10.40
Author                          : z3r0stack
Image Width                     : 72
Image Height                    : 48
Encoding Process                : Progressive DCT, Huffman coding
Bits Per Sample                 : 8
Color Components                : 3
Y Cb Cr Sub Sampling            : YCbCr4:4:0 (1 2)
Image Size                      : 72x48
Megapixels                      : 0.003
root:/$ exiftool img.jpg | grep Author
Author                          : z3r0stack
root:/$
root:/$ ls -a | grep img.jpg
img.jpg
img.jpg_original
```

#### Removing metadata

```sh
root:/$ exiftool -author= img.jpg
    1 image files updated
root:/$ exiftool img.jpg | grep Author
root:/$
```

[exiftool document](http://www.sno.phy.queensu.ca/~phil/exiftool/exiftool_pod.html)

### Steganography with Steghide

#### Installing steghide

```sh
root:/$ apt-get install steghide -y
Reading package lists... Done
```

#### Preparing files

```sh
root:/$ echo attack at dawn > message.txt
root:/$ ls
bin   dev  home  lib64  message.txt  opt      proc  run   srv  tmp  var
boot  etc  lib   media  mnt          pic.jpg  root  sbin  sys  usr
root:/$ curl https://s3.amazonaws.com/whitehatacademy/pic.jpg > pic.jpg
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  2793  100  2793    0     0  53518      0 --:--:-- --:--:-- --:--:-- 53711
root:/$
```

#### Embedding data with Steghide


```sh
root:/$ steghide embed -cf pic.jpg -ef message.txt -p hunter2
embedding "message.txt" in "pic.jpg"... done
```

The cf flag stands for the in-plain-view "cover file" meant to hide the data and ef stands for the hidden, embedded file. In this case, we chose the terrible password **hunter2** using -p passphrase flag to protect the file.

#### Extracting hidden data with Steghide

```sh
root:/$ steghide extract -sf pic.jpg
Enter passphrase:
the file "message.txt" does already exist. overwrite ? (y/n) y
wrote extracted data to "message.txt".

# exract new file 

root:/$ steghide extract -sf pic.jpg -xf secret.txt -p hunter2
wrote extracted data to "secret.txt".
```

### Encrypting, Encoding and Hashing

#### Encoding

```
root:/$ ls
bin   dev  greeting.txt  lib    media  opt   root  sbin  sys  usr
boot  etc  home          lib64  mnt    proc  run   srv   tmp  var
root:/$ cat greeting.txt
hello world
root:/$ base64 greeting.txt
aGVsbG8gd29ybGQK
root:/$ echo hello world | base64
aGVsbG8gd29ybGQK

# decode
root:/$ echo aGVsbG8gd2hpdGUgaGF0Cg== | base64 -d
hello white hat
```

#### Encrypting

```sh
root:/$ apt-get install openssl -y
Reading package lists... Done

root:/$ openssl help

Standard commands
asn1parse         ca                ciphers           cms
crl               crl2pkcs7         dgst              dhparam
dsa               dsaparam          ec                ecparam
enc               engine            errstr            exit
gendsa            genpkey           genrsa            help
list              nseq              ocsp              passwd
pkcs12            pkcs7             pkcs8             pkey
pkeyparam         pkeyutl           prime             rand
rehash            req               rsa               rsautl
s_client          s_server          s_time            sess_id
smime             speed             spkac             srp
ts                verify            version           x509
```

#### Using OpenSSL

```sh
root:/$ openssl enc -aes-256-cbc -in greeting.txt -out secret.txt
enter aes-256-cbc encryption password:
Verifying - enter aes-256-cbc encryption password:
root:/$ ls
bin   dev  greeting.txt  lib    media  opt   root  sbin        srv  tmp  var
boot  etc  home          lib64  mnt    proc  run   secret.txt  sys  usr
root:/$ cat secret.txt
Salted__±¦jÄÌM·üëz¯{¿Þroot:/$ cat greeting.txt
hello world
root:/$
```

#### Public vs private keys


decrypted file

```sh
root:/$ openssl enc -aes-256-cbc -d -in secret.txt > decrypted.txt
enter aes-256-cbc decryption password:
root:/$ ls
bin            dev           home   media  proc  sbin        sys  var
boot           etc           lib    mnt    root  secret.txt  tmp
decrypted.txt  greeting.txt  lib64  opt    run   srv         usr
root:/$ cat decrypted.txt
hello world
root:/$
```
#### RSA keys

```sh
# gen RSA private key

root:/$ openssl genrsa -out private.pem 1024
Generating RSA private key, 1024 bit long modulus
.............++++++
.............++++++
e is 65537 (0x010001)
root:/$ ls
bin            dev           home   media  private.pem  run         srv  usr
boot           etc           lib    mnt    proc         sbin        sys  var
decrypted.txt  greeting.txt  lib64  opt    root         secret.txt  tmp
root:/$ cat private.pem
-----BEGIN RSA PRIVATE KEY-----
MIICXAIBAAKBgQDJR5q+idiMqyoooXoORydJXC7xJn9Yn/jqxWjrCFurwlw9lx6L
6Ywvapvyp6zLPpXWafpFrz2BD8GfpQLZ8mkU6g3H1R0BlI7wcS0jxyJkqYSJf2Nc
7LR4dfLTPAz3xnYW91h1Jyv3sLame51twbxFi2DdCN4TT9X3Ehh1xB4DYQIDAQAB
AoGACmSgIOaNP/Y2nxJ3cvVJmggghGMwgCsCd1zqJfiwgxXuHWAIO8E7c9dVZhoy
WexJYGDog2ChFGDz5oJmu0pBErPqYPUy8lVDsF51ZjP/GGpawBX4O4p2Gn2KhWSk
P7IzyRU+VfjJgZfnDQXEOaXJmsi3WuYXbXVi2NQDPg8YDoECQQDus4ai8DU00r0i
6xVA1bgua5ogvguWt2lO9PFR5ayW0+9NshBYG68eyEYSnnCVlXbmL8KT1HlDJWUl
FHn1BYRNAkEA193R3veTeBfDyUhcfW0FVfDOomd5E0rBaS9Jd6Vz2gllULq6NWHO
Nn9Ak0QGtBNlxRsK6kU/gq5IyGVDprCVZQJAGh9DaKlo6TL2x896L/IzicD0yQiD
NCc2OxHLJu8/h/IBijsmVr4Q2AmKwZbdM0F8FYy8enkSHCsHeptXDV1hMQJBAMLL
xQuz1jvVFjSZO/1jWCFJgO5E+ZlTKF3G8kEp6PWk7OyA1HA/plq/UoKSLIprxrar
xJnLi5hdtghAeV/+kZECQG4LU+wvcjQvQiviaXR7MRrL2CIIXNIg05ThqyHWHl4T
68kGAOSyc7P/sIO1upcJz0Uvv8ghf3O8D2fGz0qKWbs=
-----END RSA PRIVATE KEY-----

# use private key generate public key

root:/$ openssl rsa -in private.pem -out public.pem -outform PEM -pubout
writing RSA key
root:/$ openssl rsautl -encrypt -inkey public.pem -pubin -in greeting.txt -out rsa-encrypt.txt
root:/$ ls
bin            etc           lib64  private.pem  rsa-encrypt.txt  srv  var
boot           greeting.txt  media  proc         run              sys
decrypted.txt  home          mnt    public.pem   sbin             tmp
dev            lib           opt    root         secret.txt       usr

# encrypt file from public.pem

root:/$ openssl rsautl -encrypt -inkey public.pem -pubin -in greeting.txt -out rsa-encrypt.txt
root:/$ ls
bin            etc           lib64  private.pem  rsa-encrypt.txt  srv  var
boot           greeting.txt  media  proc         run              sys
decrypted.txt  home          mnt    public.pem   sbin             tmp
dev            lib           opt    root         secret.txt       usr
root:/$ cat rsa-encrypt.txt
>ÆÃf38òê£¾ÛÜ¢Àt

ArOÓnºKkAºF®[ûº,û4Ôã$c¯CüØ¶ºM²<ÔÙ×â¸y:gcÿ9ÐVl®uO¥õXÆIëRK£*Ü¸dIA{ñBéoº/$

# decrypted file from private.pem

root:/$ openssl rsautl -decrypt -inkey private.pem -in rsa-encrypt.txt -out rsa-decrypted.txt
root:/$ cat rsa-decrypted.txt
hello world
root:/$
```

#### Hashing

```sh
root:/$ echo 'hello' | md5sum
b1946ac92492d2347c6235b4d2611184  -
root:/$ echo 'hello!' | md5sum
8b8db3dfa426f6bdb1798d578f5239ae  -
root:/$ echo 'long input string' | md5sum
9c478511c58a32dd7ee00d33015d758f  -
root:/$ ls
bin            greeting.txt  mnt          root               secret.txt  var
boot           home          opt          rsa-decrypted.txt  srv
decrypted.txt  lib           private.pem  rsa-encrypt.txt    sys
dev            lib64         proc         run                tmp
etc            media         public.pem   sbin               usr
root:/$ md5sum greeting.txt
6f5902ac237024bdd0c176cb93063dc4  greeting.txt
root:/$
```

### tcpdump Basics

#### Introduction

...

#### Prepare Workstation

```sh
root:/$ apt-get update && apt-get install tcpdump wget p7zip -y

root:/$ ls
bin   dev  home  lib64  mnt  proc  run   srv  tmp  var
boot  etc  lib   media  opt  root  sbin  sys  usr
root:/$ cd /root/
root:~$ ls
record.sh

# download capture

root:~$ wget https://s3.amazonaws.com/whitehatacademy/PCAP_tcpdump.7z
--2017-11-27 17:31:56--  https://s3.amazonaws.com/whitehatacademy/PCAP_tcpdump.7z
Resolving s3.amazonaws.com (s3.amazonaws.com)... 52.216.98.197
Connecting to s3.amazonaws.com (s3.amazonaws.com)|52.216.98.197|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 8974 (8.8K) [binary/octet-stream]
Saving to: 'PCAP_tcpdump.7z'

PCAP_tcpdump.7z      100%[=====================>]   8.76K  --.-KB/s    in 0s

2017-11-27 17:31:56 (143 MB/s) - 'PCAP_tcpdump.7z' saved [8974/8974]

root:~$ 7zr e PCAP_tcpdump.7z

7-Zip (a) [64] 16.02 : Copyright (c) 1999-2016 Igor Pavlov : 2016-05-21
p7zip Version 16.02 (locale=C,Utf16=off,HugeFiles=on,64 bits,2 CPUs Intel(R) Xeon(R) CPU E5-2676 v3 @ 2.40GHz (306F2),ASM,AES-NI)

Scanning the drive for archives:
1 file, 8974 bytes (9 KiB)

Extracting archive: PCAP_tcpdump.7z
--
Path = PCAP_tcpdump.7z
Type = 7z
Physical Size = 8974
Headers Size = 195
Method = LZMA:23
Solid = +
Blocks = 1

Everything is Ok

Files: 2
Size:       30141
Compressed: 8974
root:~$
```

#### Read packets from the wire

```
root:~$ tcpdump -D
1.eth0 [Up, Running]
2.eth1 [Up, Running]
3.any (Pseudo-device that captures on all interfaces) [Up, Running]
4.lo [Up, Running, Loopback]
5.nflog (Linux netfilter log (NFLOG) interface)
6.nfqueue (Linux netfilter queue (NFQUEUE) interface)
root:~$ tcpdump -i eth0
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
```

#### tcpdump Output

![](http://www.clipular.com/c/5830995667582976.png?k=FkdTFOapsSVGu08tyiWajqcuGHk)

#### Read packets from a file

```sh
root:~$ tcpdump -r http.cap
```

#### tcpdump Expressions (filters

pcap-filter

- Common types (type):
	- host - filter by IP address or hostname
	- net - filter by a network
	- port - filter by tcp or udp port number
- Common directions (dir):
	- src - source
	- dst - destination
- Common protocols (proto):
	- arp
	- icmp
	- ip
	- tcp
	- udp

#### tcpdump Expressions (filters) Practice



## Forensic Analysis

### Analyzing logs with bash commands

#### Find the length of a string

