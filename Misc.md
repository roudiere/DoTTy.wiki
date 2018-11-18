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

### Another merge attempt
I've come to accept that for DoTTy the best method of decoding is most likely iterative in Python. However, after moving generate / lookup to a separate function, part of me had hope that recursion could possibly be viable again. Once I was testing the previous failing merge code, I decided it to give it another shot.

This time, instead of splitting the array in half each time until an array length was 4, then deferring to an `O(n)` algorithm I wanted to split the image all the way down to the chunk.

The algorithm looks as follows:
```python
def recur_decode(arr):
    # base cases
    # if arr rows length == 4:
        # if the first row's length is 2
            # decode and return
        # if the columns can be split in half: (the next row is splittable)
            # left, right = the left and right half of arr by element
            # result_l = recur_decode(left)
            # result_r = recur_decode(right)
            # return result_l + result_r with or without a newline (depending on size of arr[i])
        # else:
           # let n = len(row), d = 2
           # left, middle, right = [:(n-d)/2], [(n-d)/2:(n+d)/2], [(n+d)/2:] 
           # (basically handling the middle and passing the ends to recursive calls, assuming they'll work)
           # result_l = recur_decode(left)
           # result_m = decode(middle)
           # result_r = recur_decode(right)
           # return result_l + result_m + result_r with or without a newline
    # else if larger than 4:
        # do the same as above, except:
            # n = len(arr), d = 4
            # slice arr by rows, not cols
            # middle = recur_decode(middle) (since base cases have not been hit yet)  
``` 

#### Testing
Below are results of testing iterative (current) implementation versus merge implementation:

![Iterative vs merge](https://github.com/roudiere/DoTTy/blob/master/img/ss/running_times.png)

The results aren't surprising after following a similar analysis from above. The leading component is `O(n^2)`.

Horizontal versus vertical iteration
-------------------------------------
When iterating through a 2-dimensional array, it is often better to iterate horizontally rather than vertically ([related text](http://lbrandy.com/blog/2009/03/more-cache-craziness/)).

The current implementation uses horizontal iteration, with a quick `O(n)` pre-initialization beforehand:

![Horizontal vs vertical iteration, 2D array](https://github.com/roudiere/DoTTy/blob/master/img/ss/horiz_iteration.png)

Here is the process used in this project, visually. Not shown are pre-initialization and the generated keys used to return Unicode symbols. (component in diagram explained [below](https://github.com/roudiere/DoTTy/wiki/Misc#finding-the-right-tool-for-the-job))

![Horizontal iterative chunking diagram](https://github.com/roudiere/DoTTy/blob/master/img/ss/horiz_iter_chunk.png)

I decided to put horizontal and vertical iteration to the test.

*NOTE: At the time of testing, init/decode were still two separate operations.*

Here are the results on randomly generated 2D boolean arrays:

![Results](https://github.com/roudiere/DoTTy/blob/master/img/ss/vert_vs_horiz.png)

where new is vertical iteration chunking and original is horizontal iteration chunking.

The processes aren't equal in time complexity -- it was a bit more difficult to write a concise algorithm for DoTTy's chunking process, whereas the horizontal iteration algorithm was very intuitive.

However, that may further show that `horizontal iteration > vertical iteration` for 2-dimensional arrays.

#### Optimization
I recently realized that decoding and iterating could (and most likely should) be done simultaneously, as decoding by itself is an `O(1)` operation. This would save time in the long run as less `O(n^2)` code then has to run.

The optimization changed the process from `2 * O(n^2 + n)` to `O(n^2 + 3n)`, so not a significant change but because DoTTy doesn't work with extreme resolutions the improvement is noticeable.

![Slight optimization](https://github.com/roudiere/DoTTy/blob/master/img/ss/optimization_1.png)

#### Decoding
When I first started this project, I had a clear plan in mind:
   * create a `table` I could use for lookup
   * convert `image` to `black & white`
   * change `pixels` to Unicode character by looking at the photo in groups of `8`: 4 rows, 2 columns [(example)](https://www.compart.com/en/unicode/U+284B)

The first implementation, while straightforward, was not efficient. Most importantly I wasn't taking advantage of my main resource efficiently, and it was severely [hurting DoTTy's performance](https://github.com/roudiere/DoTTy/blob/master/CHANGELOG.md#run-times-1).

The most intensive part of DoTTy was decoding; for `1920x1080` resolution images, DoTTy took minutes to run.

The reason for this was that the dictionary wasn't being used well. The dictionary is organized as follows:
```python
self.u_braille = {
    "key": [chunk_rep, "str"],
    ...
}
```
where: 
   * `chunk_rep` is a `bool[]` representing the list of locations `[1, 4, 2, 5, 3, 6, 7, 8]` for the photo on [this](https://en.wikipedia.org/wiki/Braille_Patterns#Identifying,_naming_and_ordering) Wikipedia page 
   * `"key"` is which locations are `on` or `True`, and 
   * `"str"` is the Unicode character which matches the group.

DoTTy originally used a linear search *and* `numpy.array_equal(chunk, chunk_rep)` (which may or may not short circuit) to find the right character. As one can imagine, pairing this with iterating through the image one chunk at a time led to *terrible* performance.

The first optimization was to compare the length of a key in `u_braille` with the number of `True` values in a chunk. This `O(1)` comparison would short-circuit the `numpy.array_equal()` comparison, speeding up the process by removing most of the search space. It definitely [helped](https://github.com/roudiere/DoTTy/blob/master/CHANGELOG.md#dotspydotblockconvert_chunk-1), but the primary data structure still wasn't being used to its potential.

#### Finding the right tool for the job

Dictionaries are most useful for searching; it's why I decided to implement one in the first place and went through the trouble of writing all of the keys.

Although... that actually wasn't necessary.

Couldn't I just count to **8**, adding a number to a string if its corresponding location is `on`?

![Decoder](https://github.com/roudiere/DoTTy/blob/master/img/ss/gen_key.png)

Thus, a new solution was born.

Keys could now be generated in constant time with no effort thanks to the way the dictionary was built and the nature of the problem, and the time it took DoTTy to run decreased significantly. All with writing essentially a single line of code.

![Key generating code](https://github.com/roudiere/DoTTy/blob/master/img/ss/key_gen_code.png)

List comprehension
------------------
When trying to optimize the chunking process, I experimented with list comprehensions as a means of speeding up the operation.

The algorithm was already at point where doing this would not benefit run time, but I had to learn that for myself.

Here is a list comprehension for chunking image values for parsing in the way that DoTTy does:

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