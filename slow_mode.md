# What does `Slow mode` do?

`Slow mode` re-groups the picture for chunking `1` chunk at a time.

When `slow mode` is enabled, the program runs the original functioning algorithm I first wrote (modified a bit for speed purposes out of necessity). It's obviously quite inefficient (was *much* worse), but it rarely produced poor results. I'm not saying that it always created *great* reconstructions, but rather that it was quite reliable.

[Blurb about slow mode and the subsequent update](https://github.com/roudiere/dotty/blob/master/CHANGELOG.md#run-times-1)

I've decided to leave it for now as I feel it's a bit more reliable at higher resolutions than the current version (just speaking from anecdotal evidence).

The only change to the original code is the lookup: 
   * a `list` is created to hold the chunks for a given row, then that row is fed to `convert_chunk()`. 
   * The `list` is then re-populated on the next iteration of the outer loop.