Welcome to the Duperemove wiki!

Please keep in mind that this wiki a work in progress, and I am very early in the process of filling out these pages.

# What is Duperemove

___From the README:___

Duperemove is a simple tool for finding duplicated extents and
submitting them for deduplication. When given a list of files it will
hash their contents on a block by block basis and compare those hashes
to each other, finding and categorizing extents that match each
other. When given the -d option, duperemove will submit those
extents for deduplication using the btrfs-extent-same ioctl.

# Duperemove User Documentation
[Frequently Asked Questions (for git master)](https://github.com/markfasheh/duperemove/blob/master/FAQ.md)

[README and Usage Examples (for git master)](https://github.com/markfasheh/duperemove/blob/master/README.md)

# Duperemove Design

TODO: Description of duperemoves 3 steps of operation

TODO:     - Document cpu / memory / disk usage for each step

# Testing and Performance

[How to test duperemove performance](https://github.com/markfasheh/duperemove/wiki/Performance-Testing)

Performance numbers
 - [2014-11-14](https://github.com/markfasheh/duperemove/wiki/Performance-Numbers)

# Development

[Tasks](https://github.com/markfasheh/duperemove/wiki/Development-Tasks)