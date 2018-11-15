Process
=======
The process is split into four sections:
  * [`helpers.py`](https://github.com/roudiere/dotty/wiki/helpers.py)
     * helper functions that are less relevant to the overall functionality of the program
  * [`dotty.py`](https://github.com/roudiere/dotty/blob/master/libs/dotty.py)
     * handle user input
     * run correct instance of `ImageConv` based on user input
  * [`picHandler.py`](https://github.com/roudiere/dotty/wiki/picHandler.py)
     * create `np.array` holding bi-leveled values from image
        > The default method of converting a greyscale (“L”) or “RGB” image into a bilevel (mode “1”) image uses Floyd-Steinberg dither to approximate the original image luminosity levels.
     
        https://pillow.readthedocs.io/en/3.1.x/reference/Image.html
        * use `size.X, size.Y` given by user to resize image to be of size `m / 2, n / 4`
     * create a `DotBlock` object to handle the conversion to strings of Unicode
        * run `DotBlock.convert()`
  * [`dots.py`](https://github.com/roudiere/dotty/wiki/dots.py)
     * handle conversion of `boolean` 2-dimensional array to a series of Unicode strings
     * This operation is split into four operations:
        1. Generate `size.Y / 4` chunks: `O(n)`
        1. Initialize the chunks: move towards `size.X`, adding chunks to the container of the original chunks: `O(n^2)`
        1. Decode the chunks, row by row: `O(n) * O(n) = O(n^2)`
        1. Write each line to file: `O(n)`
     * Total complexity: `O(n) + O(n^2) + O(n^2) + O(n) = 2 * O(n^2 + n) --> O(n^2)`
        * running time depends on picture size / area



