Miscellaneous
=============
Merge Algorithm
---------------
I wrote a merge algorithm in hopes that I could speed up the chunking process, figuring that if the rows were split in a binary manner the `O(n)` operations could run at `O(n)` + `O(n log n)`, the depth to descend.

However, one must always be careful with recursion: it's not always an improvement.

#### Algorithm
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

#### Analysis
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

So the algorithm is... not quite linear.

Note that `d = log_2(x)` (e.g. `n = 1024, d = log_2(1024) = 10`)

This means the algorithm is `O(2^{log_2(n)} * n) = O(n * n) = O(n^2)`.

As the results show, the implementation of recursion does not improve the code.

#### Edit
   * Moved the lookup search to run outside of `merge_decode`. It improved run time significantly but is still miles behind the current chunking algorithm.

   * Also moved the chunking code to a separate function call -- not sure if that would help at all

#### Testing
Below are results of testing iterative (current) implementation versus merge implementation:

![Iterative vs merge](https://github.com/roudiere/dotty/blob/master/img/ss/running_times.png)

After testing all without printing, it seems that using a list comprehension for decoding speeds up the process somewhat (was used in implementation of `merge_decode`).

More on [list comprehensions](https://github.com/roudiere/dotty/wiki/Misc/#list-comprehension) below.

Chunking process
----------------
Horizontal versus vertical iteration
-------------------------------------
When iterating through a 2-dimensional array, it is often better to iterate horizontally rather than vertically ([related text](http://lbrandy.com/blog/2009/03/more-cache-craziness/)).

The current implementation uses horizontal iteration, with a quick pre-initialization beforehand:

![Horizontal vs vertical iteration, 2D array](https://github.com/roudiere/dotty/blob/master/img/ss/horiz_iteration.png)

Never really considering trying to implement vertical iteration, I decided to test both.

Here are the results on randomly generated 2D boolean arrays:

![Results](https://github.com/roudiere/dotty/blob/master/img/ss/vert_vs_horiz.png)

where new is vertical iteration chunking and original is horizontal iteration chunking.

The processes aren't equal in time complexity -- it was a bit more difficult to write a concise algorithm for Dotty's chunking process, whereas the horizontal iteration algorithm was very intuitive.

However, that may further show that horizontal iteration > vertical iteration.

List comprehension
------------------
When trying to optimize the chunking process, I experimented with list comprehensions as a means of speeding up the operation.

The algorithm was already at point where doing this would not benefit run time, but I had to learn that for myself.

Here is a list comprehension for chunking image values for parsing in the way that Dotty does:

```python
>>> import numpy as np
>>> import random
>>> x = 2
>>> CHUNK_LENGTH = 4
>>> CHUNK_WIDTH = 2
>>> min = 10**x
>>> max = 10**(x+1)
>>> rand_X = random.randint(min, max)
>>> rand_Y = random.randint(min, max)
>>> img = np.asarray([[random.random() < 0.45 for _ in range(rand_X)] for _ in range(rand_Y)])
>>> rows = [img[[sorted(t) for t in [[[int(i+CHUNK_LENGTH*j) 
        for i in [int(z) for z in [x for x in ((" ".join([str(_) for _ in range(CHUNK_LENGTH)]) + " ") * CHUNK_WIDTH).split(" ") if x != '']]
        for j in range(rand_Y//CHUNK_LENGTH)][k::rand_Y//CHUNK_LENGTH] for k in range(rand_Y//CHUNK_LENGTH)][i%CHUNK_WIDTH] 
            for i in range(rand_X)]], sorted([[t for t in [[b+CHUNK_WIDTH*k for b in t] 
            for t in [[int(z) for z in [n for n in ((" ".join([str(_) for _ in range(CHUNK_WIDTH)]) + " ") * CHUNK_LENGTH).split(" ") if n != '']]] 
            for k in range(rand_X//CHUNK_WIDTH)]] for _ in range(CHUNK_WIDTH)][0][:] + [[t for t in [[b+CHUNK_WIDTH*k for b in t] 
                for t in [[int(z) for z in [n for n in ((" ".join([str(_) for _ in range(CHUNK_WIDTH)]) +" ") * CHUNK_LENGTH).split(" ") if n != '']]] 
                for k in range(rand_X//CHUNK_WIDTH)]] for _ in range(CHUNK_WIDTH)][1][:])][i::rand_Y//CHUNK_LENGTH] for i in range(rand_Y//CHUNK_LENGTH)]
>>>
```

Try running *that*! *(Actually don't, it's **quite** computationally inefficient.)*