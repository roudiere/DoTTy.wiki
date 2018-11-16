# What does `slow mode` do?

`Slow mode` re-groups the picture for decoding `1` chunk at a time.

When `slow mode` is enabled, the program runs the original functioning algorithm (modified a bit for speed purposes out of necessity). It's less efficient (speed-wise) than the algorithm currently used, but it rarely produced poor results. Not saying that it always created *great* reconstructions, but rather that it was quite reliable.

[Blurb about slow mode and the subsequent update](https://github.com/roudiere/dotty/blob/master/CHANGELOG.md#run-times-1)

I've decided to leave it for now as I feel it's a bit more reliable at higher resolutions than the current version (just speaking from anecdotal evidence).

The only change to the original code is the lookup: 
   * a `list` is created to hold the chunks for a given row, then that row is fed to `convert_chunk()`. 
   * The `list` is then re-populated on the next iteration of the outer loop.