Process
=======
The process is split into four sections:
  * [`helpers.py`](https://github.com/roudiere/dotty/wiki/helpers.py)
     * helper functions that are less relevant to the overall functionality of the program
  * [`dotty.py`](https://github.com/roudiere/dotty/blob/master/libs/dotty.py)
     * handle user input
     * run correct instance of `ImageConv` based on user input (see [`ImageConv`](https://github.com/roudiere/dotty/wiki/picHandler.py#classes))
  * [`picHandler.py`](https://github.com/roudiere/dotty/wiki/picHandler.py)
     * create `numpy.array` holding bilevel values from image
        > The default method of converting a greyscale (“L”) or “RGB” image into a bilevel (mode “1”) image uses Floyd-Steinberg dither to approximate the original image luminosity levels.
     
        https://pillow.readthedocs.io/en/3.1.x/reference/Image.html#PIL.Image.Image.convert
        * use `(size.X, size.Y)` given by user to resize image to be of size `(2m, 4n)`
     * create a `DotBlock` object to handle the conversion to strings of Unicode
        * run `DotBlock.convert()`
  * [`dots.py`](https://github.com/roudiere/dotty/wiki/dots.py)
     * handle conversion of `boolean` 2-dimensional array of size `(2m, 4n)` to a series of Unicode strings
     * This operation is split into four sub-operations:
        1. Generate `size.Y / 4` chunks: `O(n)`
        1. Initialize the chunks: `O(n^2)`
           * traverse the image from left to right, adding chunks to the ends of the original chunks in the container
           * `chunks * (size.X // RESOLUTION_FACTOR)`: `O(n) * O(n) = O(n^2)`
        1. Decode the chunks, row by row: `O(n^2)`
           * lookup involves building a key in constant time and then searching: 
              * `build key + search = O(8) + O(1) = 9 * O(1) = O(1)` 
           * this is done for each chunk in a row: `O(n) * O(1) = O(n)`
           * then, this is done for all rows: `O(n) * O(n) = O(n^2)`
        1. Write each decoded chunk line to file: `O(n)`
     * Total complexity: `O(n) + O(n^2) + O(n^2) + O(n) = 2 * O(n^2 + n)` which tends to `O(n^2)`