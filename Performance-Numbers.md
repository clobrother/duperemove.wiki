_This page is a work in progress_

With this page I want to provide some example performance numbers so users have an idea of what to expect when they run duperemove on non-trivial data sets.

The following tests were run on a Dell Precision T3610 workstation with a copy of `/home` from my workstation rsynced to a fresh btrfs partition. You can find more information about the hardware and software setup [here](https://github.com/markfasheh/duperemove/wiki/Precision-T3610-Info)

I used revision [ca28e1d7ab568e8ce4756f377f9fbeba1fd282aa](https://github.com/markfasheh/duperemove/commit/ca28e1d7ab568e8ce4756f377f9fbeba1fd282aa) from duperemove.git, which resolves to [v0.09beta2](https://github.com/markfasheh/duperemove/tree/v0.09.beta2) + a couple of bug fixes.

There are 1151400 files in the data set. Of those files, duperemove finds 1151142 to be hashable. Average size of the files works out to about 700K but the truth is that it's a very mixed set of general user data (dotfiles, dotfile directories, source code, documents) and media files (ISO images, music, movies, books).

The first two tests measure performance of the file hash and extent finding steps independent of each other. Finally we do a full combined run with dedupe to get a more realistic test.

### File scan / hash performance

___NOTE: for this test I forgot to reboot after copying the data set over so it's faster than it would be from cold-cache state. The full run below was done after a reboot and is anyway more representative of what an end user might actually do.___

    weyoun2:~ # time ./duperemove -hr --hash-threads=16 --write-hashes=/root/slash-home-pre-dedupe.dup /btrfs/ &> slash-home-write-hashes.log

    real    25m43.696s
    user    77m29.084s
    sys     5m20.712s

### Find extents performance

    weyoun2:~ # time ./duperemove --read-hashes=/root/slash-home-pre-dedupe.dup &> /dev/null
    real    18m2.627s
    user    18m0.980s
    sys     0m1.576s

### Full run

We reboot to run with no disk cache present. The numbers until now were just breaking down the first two steps for informational purposes. This is representative of what a user would actually experience if they ran duperemove against this data set. I saved the results to a file to check for errors.

    weyoun2:~ # time ./duperemove -dhr --hash-threads=16 /btrfs/ &> full_run.txt
