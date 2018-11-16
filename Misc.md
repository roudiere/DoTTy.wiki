Miscellaneous
=============

Chunking process
----------------
When trying to optimize the chunking process, I experimented with list comprehensions as a means of speeding up the operation.

Here is a list comprehension for chunking image values for parsing in the way that Dotty does:

```python
>>> import numpy as np
>>> import random
>>> x = 2
>>> min = 10**x
>>> max = 10**(x+1)
>>> rand_X = random.randint(min, max)
>>> rand_Y = random.randint(min, max)
>>> img = np.asarray([[random.random() < 0.45 for _ in range(rand_X)] for _ in range(rand_Y)])
>>> rows = [img[[sorted(t) for t in [[[int(i + 4 * j) 
        for i in [int(z) for z in [x for x in ((" ".join([str(_) for _ in range(4)]) + " ") * 2).split(" ") if x != '']]
        for j in range(rand_Y //4)][k::rand_Y//4] for k in range(rand_Y//4)][i%2] 
            for i in range(rand_X)]], sorted([[t for t in [[b+2*k for b in t] 
            for t in [[int(z) for z in [n for n in ((" ".join([str(_) for _ in range(2)]) + " ") * 4).split(" ") if n != '']] ] 
            for k in range(rand_X //2) ]] for _ in range(2)][0][:] + [[t for t in [[b+2*k for b in t] 
                for t in [[int(z) for z in [n for n in ((" ".join([str(_) for _ in range(2)]) +" ") * 4).split(" ") if n != '']] ] 
                for k in range(rand_X //2) ]] for _ in range(2)][1][:])][i::rand_Y//4] for i in range(rand_Y//4)]
>>>
```

Try running *that*! *(Actually don't, it's **quite** computationally inefficient.)*