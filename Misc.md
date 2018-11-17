Miscellaneous
=============
Chunking process
----------------
### Merge chunking
I wrote a merge algorithm in hopes that I could speed up the chunking process, figuring that if the rows were split in a binary manner the `O(n)` operations could run at `O(n)` + `O(n log n)`, the depth to descend.

However, one must always be careful with recursion: it's not always an improvement. The framework has to be appropriate and the implementation has to be clean.

#### Algorithm
The algorithm works as follows:
```python
def merge_chunk():
    # Check size of array: O(1)
    # If array is smaller than the size of a chunk, width-wise: # kill program (initialization issues)
        # If array is the size of a chunk, width-wise:
            # Index chunks in row: O(n)
            # Return text
        # Else:
            # Split array into left and right: O(1)
            # Run merge_decode(left)
            # Run merge_decode(right)
            # Return left + right
```

#### Analysis
However, after running, it was discovered to be slower than `slow mode`. So I reconsidered the reasoning:
  
   * Assume `merge_chunk` runs without fail.
   * If `merge_chunk` is only ran once:
      * comparison: one `O(1)` operation
      * indexing: `O(n)`
      * total: `O(1) + O(n) = O(n + 1) = O(n)`
   * Else:
      * `merge_chunk` will continue to split
      * consider what happens as the depth `d` increases (`d = 0`: the first comparisons):
         * at the final layer, `d = t`:
            * there are around `2^d - 1 O(1)` operations performed (excluding splits)
               * this can be expressed as `O(2^d - 1) = O(2^d)`
            * there are `2^(d - 1) O(n)` operations performed
               * this can be expressed as `(1/2)*2^d O(n) = O(2^dn)`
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

#### Optimization
I recently realized that decoding and iterating could (and most likely should) be done simultaneously, as decoding by itself is an `O(1)` operation. This would save time as less `O(n^2)` code then has to run.

The optimization changed the process from `2 * O(n^2 + n)` to `O(n^2 + 3n)`, so not a significant change but because Dotty doesn't work with extreme resolutions the improvement is noticeable.

![Slight optimization](https://github.com/roudiere/dotty/blob/master/img/ss/optimization_1.png)

#### Decoding
When I first started this project, I had a clear plan in mind:
   * create a `table` I could use for lookup
   * convert `image` to `black & white`
   * change `pixels` to Unicode character by looking at the photo in groups of `8`: 4 rows, 2 columns [(example)](https://www.compart.com/en/unicode/U+284B)

The first implementation, while straightforward, was not efficient. Most importantly I wasn't taking advantage of my main resource efficiently, and it was severely [hurting Dotty's performance](https://github.com/roudiere/dotty/blob/master/CHANGELOG.md#run-times-1).

The most intensive part of Dotty was decoding; for `1920x1080` resolution images, Dotty took minutes to run.

The reason for this was that the dictionary wasn't being used well. The dictionary looks as follows:
```python
"key": [bool[], "str"]
```
where `bool[]` is the list of locations `[1, 4, 2, 5, 3, 6, 7, 8]` for the photo on [this](https://en.wikipedia.org/wiki/Braille_Patterns#Identifying,_naming_and_ordering) Wikipedia page, `"key"` is which locations are `on` or `True`, and `"str"` is the Unicode character which is identical to the group.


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