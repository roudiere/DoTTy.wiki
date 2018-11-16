picHandler.py
=============
# Classes
```python
class ImageConv:
    # converts image to bilevel image
    # then stores the data as a numpy array for manipulation
```

# Functions
```python
def __init__(self, pic, filename="output.txt", size=(240, 240), 
             leave_size=False, debug=False, invert=True, slow_mode=False, res_mode=2):
    # creates a numpy array representing a bilevel version of pic
    # and passes it to DotBlocks for manipulation

    # NOTE: path to picture (pic) is the only required input.
```

### Example usage
```python
>>> from pichandler import ImageConv
>>> ic = ImageConv("../img/user_images/kingfisher.jpg", filename="kf", leave_size=True, invert=False, res_mode=1)
================================================
Dotty, for pixels to Unicode .txt (v0.2.1)
================================================
[*] Size: 960x636
[*] Rows: 240, Cols: 159
[*] Resolution: [1:1]
================================================
[*] Writing to ../out/kf.txt...
================================================
[*] Creating chunks... [##########] 100% 0.0008s
[*] Initializing...    [##########] 100% 0.2864s
[*] Decoding...        [##########] 100% 0.2843s
[*] Writing to file... [##########] 100% 0.0032s
================================================
[+] Output sent to ../out/kf.txt.
>>>
```