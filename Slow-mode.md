# What does `slow mode` do?

`Slow mode` re-groups the picture for decoding `1` chunk at a time.

When `slow mode` is enabled, the program runs the original functioning algorithm (modified a bit for speed purposes out of necessity). It's less efficient (speed-wise) than the algorithm currently used, but it rarely produced poor results. Not saying that it always created *great* reconstructions, but rather that it was quite reliable.

[Blurb about slow mode and the subsequent update](https://github.com/roudiere/dotty/blob/master/CHANGELOG.md#changed)

I've decided to leave it for now as I feel it's a bit more reliable at higher resolutions than the current version (just speaking from anecdotal evidence).

The following changes have been to the original code: 
   * lookup time: `O(1)`
   * decode while iterating