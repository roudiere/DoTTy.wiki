helpers.py
==========

```python
def die(message): 
    # print status and exit
```

```python
def print_stats(message):
    # print statistics about image
```

```python
def update_progress(progress, message, bar_length=10):
    # updates progress on action
    # uses sys.stdout
```

```python
def show_current_progress(current_progress, message, debug):
    # updates progress on action
    # uses sys.stdout
```

```python
def out_success(message, longest_message, clock, td):
    # print operation time on success
    # operation time = td - clock
```