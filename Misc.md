Miscellaneous
=============
Merge Algorithm
---------------
I wrote a merge algorithm in hopes that I could speed up the chunking process, figuring that if the rows were split in a binary manner the `O(n)` operations could run at `O(n)` + `O(n log n)`, the depth to descend.

However, one must always be careful with recursion: it's not always an improvement.

The algorithm works as follows:
```python
def merge_decode():
    # Check size of array: O(1)
    # If array is smaller than the size of a chunk, width-wise: # kill program (initialization issues)
        # If array is the size of a chunk, width-wise:
            # Index chunks in row: O(n)
            # Decode chunks: O(n)
            # Return text
        # Else:
            # Split array into left and right: O(1)
            # Run merge_decode(left)
            # Run merge_decode(right)
            # Return left + right
```

However, after running, it was discovered to be slower than `slow mode`. So I reconsidered the reasoning:
  
   * Assume `merge_decode` runs without fail.
   * If `merge_decode` is only ran once:
      * comparison: one `O(1)` operation
      * indexing and decoding: `O(n) + O(n) = O(2n)`
      * total: `O(1) + O(2n) = O(2n + 1) = O(n)`
   * Else:
      * `merge_decode` will continue to split
      * consider what happens as the depth `d` increases (`d = 0`: the first comparisons):
         * at the final layer, `d = t`:
            * there are around `2^d - 1 O(1)` operations performed (excluding splits)
               * this can be expressed as `O(2^d - 1) = O(2^d)`
            * there are `2^(d - 1) O(2n)` operations performed
               * this can be expressed as `(1/2)*2^d O(2n) = O(2^dn)`
         * so the total is `O(2^dn) + O(2^d) = O(2^d(n + 1)) = O(2^dn)`

So the algorithm is.. not quite linear.

Note that `d = log_2(x)` (e.g. `n = 1024, d = log_2(1024) = 10`)

This means the algorithm is `O(2^{log_2(n)} * n) = O(n * n) = O(n^2)`.

As the results show, the implementation of recursion does not improve the code.

#### Edit
Moved the lookup search to run outside of `merge_decode`. It improved run time significantly but is still miles behind the current chunking algorithm.

Chunking process
----------------
When trying to optimize the chunking process, I experimented with list comprehensions as a means of speeding up the operation.

The algorithm was already at point where doing this would not benefit run time, but I had to learn that for myself.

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