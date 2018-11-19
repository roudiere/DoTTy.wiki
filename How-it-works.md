Process
=======
Diagram
-------
![DoTTy structure diagram](https://github.com/roudiere/DoTTy/blob/master/img/ss/dotty_structure.png)

Explanation
-----------
The process is split into four sections:
  * [`helpers.py`](https://github.com/roudiere/dotty/wiki/helpers.py)
     * helper functions that are less relevant to the overall functionality of the program
  * [`dotty.py`](https://github.com/roudiere/dotty/blob/master/libs/dotty.py)
     * Handle user input
     * Run correct instance of `ImageConv` based on user input (see [`ImageConv`](https://github.com/roudiere/dotty/wiki/picHandler.py#classes))
  * [`picHandler.py`](https://github.com/roudiere/dotty/wiki/picHandler.py)
     * create `numpy.array` holding bilevel values from image
        > The default method of converting a greyscale (“L”) or “RGB” image into a bilevel (mode “1”) image uses Floyd-Steinberg dither to approximate the original image luminosity levels.
     
        https://pillow.readthedocs.io/en/3.1.x/reference/Image.html#PIL.Image.Image.convert
        * Use `(size.X, size.Y)` given by user to resize image to be of size `(2m, 4n)`
     * create a `DotBlock` object to handle the conversion to strings of Unicode
        * Run `DotBlock.convert()`
  * [`dots.py`](https://github.com/roudiere/dotty/wiki/dots.py)
     * Handle conversion of `numpy` `boolean` 2-dimensional array of size `(2m, 4n)` to a series of Unicode strings
     * **Operation complexity: O(n<sup>2</sup>)**
     * This operation is split into four sub-operations:
        1. Generate and decode `size.Y / 4` chunks: **O(n)**
           * First lookup, then search and return a symbol
           * Lookup involves generating a key in constant time and then searching: 
              * `build key + search` = *O(8) + O(1) = 9 * O(1) = **O(1)***
              ![lookup diagram](https://github.com/roudiere/DoTTy/blob/master/img/ss/gen_key.png)
        1. Initialize and decode the remaining chunks using horizontal iterative chunking: **O(n<sup>2</sup>)**
           * Traverse the image horizontally, adding chunks to the ends of the original chunks in the container
           * `chunks * (size.X // RESOLUTION_FACTOR)`: *O(n) * O(n) = O(n<sup>2</sup>)*
           ![Horizontal iterative chunking](https://github.com/roudiere/DoTTy/blob/master/img/ss/horiz_iter_chunk.png)
        1. Assemble the symbols into rows: **O(n)**
        1. Write each row to file: **O(n)**