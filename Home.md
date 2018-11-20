DoTTy
=====
### **Looking to draw pictures using text symbols but *ASCII* just won't cut it?**

### **Currently in a *Georges Seurat* type of mood?**

[[https://github.com/roudiere/DoTTy/blob/master/img/ss/dotty_ss.png|alt=Screenshot]]

#### Check out *DoTTy* -- a text art generator.

General
=======

DoTTy takes image files and outputs a text file with the image transformed into a grid of Braille symbols.

DoTTy scans the image in `4x2` chunks, creating a [`Unicode Braille symbol`](https://www.compart.com/en/unicode/block/U+2800) for each chunk.
The output is stored in the `out/` directory.

![DoTTy process](https://github.com/roudiere/DoTTy/blob/master/img/ss/horiz_iter_chunk.png)

You can find more images of DoTTy's output [here](https://github.com/roudiere/DoTTy/wiki/Screenshots).