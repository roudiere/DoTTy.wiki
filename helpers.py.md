helpers.py
==========
# Global variables
```python
DIVIDER  # for drawing lines
```

# Functions
```python
def next_power_of_2(x):
    # get the closest (rounded up) power of 2 to x
```

```python
def die(message): 
    # print status and exit

# example:
>>> n = 64
>>> if n & 0xd3d == 0:
...     die("Killing process")
...
>>> Killing process
>>> (exits python shell)
```

```python
def print_stats(stats_list):
    # print statistics about image

# example:
>>> print_stats([320, 725, 1240, 1569, 3071, 12052, 15495, 3642, 205]) # kingfisher.jpg -ln1   
[*] Statistics:
[*] 0 white pixels: 0.0084
[*] 1 white pixels: 0.0189
[*] 2 white pixels: 0.0324
[*] 3 white pixels: 0.0409 
[*] 4 white pixels: 0.0801
[*] 5 white pixels: 0.3145
[*] 6 white pixels: 0.4044
[*] 7 white pixels: 0.095
[*] 8 white pixels: 0.0053
>>>
```
Credit to   [https://stackoverflow.com/users/2254146/brian-khuu](https://stackoverflow.com/questions/3160699/python-progress-bar) for the original code this function was built on
```python
def update_progress(progress, message, longest_message, bar_length=10):
    # updates progress on action
    # uses sys.stdout

# example:
>>> update_progress(0.75, "[*] Sleeping...")
[*] Sleeping...        [########--] 75.0% 0
>>>
```

```python
def show_current_progress(current_progress, message, longest_message="[*] Longest message...", debug=False):
    # helper function for running update_progress on conditions
```

```python
def out_success(message, longest_message, clock, td):
    # print operation time on success
    # operation time = td - clock
    # uses sys.stdout
```