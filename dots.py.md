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
    # runs in O(n^2): n chunks * convert_chunk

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

### Example run (create a random tiny image)
```python
>>> import random
>>> x = random.randint(4, 20)
>>> y = random.randint(4, 10)
>>> x = x - (x % 2) # fit chunk width requirement
>>> y = y - (y % 4) # fit chunk length requirement
>>> x
14
>>> y
8
>>> img = [[True if random.random() < 0.65 else False] for _ in range(y)]
>>> for t in range(y):
...     for _ in range(x - 1):
...             img[t].append(True if random.random() < 0.65 else False)
... 
>>> img
(14 x 8 2-dimensional list of True / False values)
>>> import numpy as np
>>> img = np.asarray(img)
>>> from dots import DotBlock
>>> db = DotBlock(x, y, img, 1)
>>> chunks = [] 
>>> db.generate_chunks(chunks, "[*] Longest message...", False, 0.0)
[*] Creating chunks... [##########] 100% 0.0s
0.171955
>>> db.initialize_chunks(chunks, "[*] Longest message...", False, 0.0)    
[*] Initializing...    [##########] 100% 0.0003s
0.17343
>>> outfile, td = db.decode(chunks, "[*] Longest message...", False, 0.0)
[*] Decoding...        [##########] 100% 0.1747s
>>> for line in outfile:
...     print(line)
...
⣱⣱⠛⣟⠧⣯⢷⠘
⢤⢤⡷⣯⡓⡷⡮⣃
>>> db = DotBlock(x, y, img, 1)
>>> db.convert("random.txt")
[*] Resolution: [1:1]
================================================
[*] Writing to ../out/random.txt...
================================================
[*] Creating chunks... [##########] 100% 0.0s
[*] Initializing...    [##########] 100% 0.0002s
[*] Decoding...        [##########] 100% 0.0002s
[*] Writing to file... [##########] 100% 0.0004s
================================================
[+] Output sent to ../out/random.txt.
>>>
```