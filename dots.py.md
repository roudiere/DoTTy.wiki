dots.py
=======
# Classes
```python
class DotBlock:
    # converts boolean 2-dimensional lists to a list of Unicode characters, 
    # all between [U2800, U28ff].
    #
    # The values are organized as follows:
    #           ... 1 2 ...
    #           ... 3 4 ...
    #           ... 5 6 ...
    #           ... 7 8 ...
```
# Functions
```python
def __init__(self, x, y, img, res_mode=2):
    # loads .json Unicode dictionary
    # sets length, width, and image
    # as well as resolution size and statistics list

    # example:
    >>> from dots import DotBlock
    >>> import numpy as np
    >>> img = [[True, True, True, False], [True, False, True, False],\
    ... [False, False, True, False], [True, False, False, True]]
    >>> db = DotBlock(4, 4, np.asarray(img))
    >>> db
    <dots.DotBlock object at 0x103455d68>
    >>>
```

```python
def convert_chunk(self, chunks, debug):
    # converts chunks to Unicode Braille symbols
    # runs in O(n)

    # example (continued from __init__())
    >>> chunks = []
    >>> db.generate_chunks(chunks, "[*] Longest message...", False, 0.0)
    [*] Creating chunks... [##########] 100% 0.1841s
    0.184088
    >>> db.convert_chunk(chunks[0])
    '⢴'
    >>> db.initialize_chunks(chunks, "[*] Longest message...", False, 0.0)
    [*] Initializing...    [##########] 100% 0.1918s
    0.191785
    >>> db.convert_chunk(chunks[0])
    '⢴⢴'
```

```python
def generate_chunks(self, chunks, longest_message, debug, clock=-1):
    # creates size.Y // 4 chunks for semi-parallelized re-grouping
    # later in initialize_chunks()
    # runs in O(n)

    # see convert_chunk() for usage, __init__() for DotBlock instantiation
```

```python
def initialize_chunks(self, chunks, longest_message, debug, clock=-1):
    # creates the rest of the chunks, filling in each column 
    # runs in O(n^2)

    # see convert_chunk() for usage
```

```python
def decode(self, chunks, longest_message, debug, clock=-1):
    # convert chunks to Unicode Braille symbols
    # runs in O(n^2): n rows of chunks * convert_chunk

    # see example run for usage
```   

```python
def write_to_file(self, filename, chunk_length, outfile, longest_message, debug, clock=-1):
    # write rows to file
    # runs in O(n)
    # outfile: list of Unicode Braille strings
```

```python
def convert(self, filename, debug=False, slow_mode=False):
    # runs generate_chunks(), initialize_chunks(), decode(), and write_to_file(filename)
    # in sequence

    # see example run for usage
```

### Example run (generate a random small image)
```python
>>> import random
>>> x = random.randint(4, 60)
>>> y = random.randint(4, 60)
>>> x = x - (x % 2) # fit chunk width requirement
>>> y = y - (y % 4) # fit chunk length requirement
>>> x
40
>>> y
32
>>> import numpy as np
>>> img = np.asarray([[random.random() < 0.45 for _ in range(x)] for _ in range(y)])
>>> img
(32 x 40 2-dimensional list of True / False values)
>>> from dots import DotBlock
>>> db = DotBlock(x, y, img)
>>> chunks = [] 
>>> db.generate_chunks(chunks, "[*] Longest message...", False, 0.0)
[*] Creating chunks... [##########] 100% 0.0001s
0.274494
>>> db.initialize_chunks(chunks, "[*] Longest message...", False, 0.0)    
[*] Initializing...    [##########] 100% 0.0009s
0.277736
>>> out, clock = db.reassemble(chunks, "[*] Longest message...", False, 0.0)
[*] Reassembling...    [##########] 100% 0.0001s    
>>> for line in out:
...     print(line)
... 
⢝⢝⡤⡯⣮⣈⣚⢐⢲⠌⠺
⡝⡝⠢⢧⢨⡢⡯⡻⡄⢔⣿
  ⣁⣌⢶⡮⣛⢚⣇⢴⢲
⢻⢻⡤⡌⠇⠏⢞⢨⡮⠃⣲
⣩⣩⡚⣸⣯⢞⣜⣹⢊⣖⡂
⣤⣤⢱⠵⡁⢶⢡⢷⢫⣾⠊
⢱⢱⡙⢀⡩⢠⣮⡽⣯⢸⠶
⠤⠤⣪⠺⢥⣬⣥⠆⢀⣭⠇
>>> db = DotBlock(x, y, img)
>>> db.convert("random.txt")
[*] Resolution: [1:2]
================================================
[*] Writing to ../out/random.txt...
================================================
[*] Creating chunks... [##########] 100% 0.0001s    
[*] Initializing...    [##########] 100% 0.0008s    
[*] Reassembling...    [##########] 100% 0.0001s    
[*] Writing to file... [##########] 100% 0.0005s    
================================================
[+] Output sent to ../out/random.txt.
>>>
```