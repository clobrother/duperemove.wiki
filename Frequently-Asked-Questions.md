## Is there an upper limit to the amount of data duperemove can process?

Aside from cpu time, duperemove needs lots of memory to store block hashes. This can be alleviated by using larger block sizes (every step up in block size halves the number of hashes we need to store).

v0.08 of duperemove was been tested on small numbers of VMS or iso
files (5-10). It can probably scale the number of images higher than that to maybe about 50 or so. The extent search in v0.08 is not well optimized and is severely impacted by the total number of hashes present.

v0.09 of duperemove (in development) is targeted to handle much larger sets of data via a better extent search, and better file scan / checksum stage. On a recent test, it scanned, hashed and deduped a data set of 760 gigs in about 90 minutes.

A primary development goal is that future versions of duperemove will handle even larger data sets.

## Why does duperemove not print out all duplicate extents?

Internally duperemove is classifying extents based on various criteria
like length, number of identical extents, etc. The printout we give is
based on the results of that classification.


## How can I find out my space savings after a dedupe?

Duperemove will print out an estimate of the saved space after a dedupe operation for you. It is common for btrfs space reporting to be 'behind' while delayed updates get processed so `df` doesn't always show the most up to date information. Instead, use `btrfs fi df` before and after the dedupe operation to see where the space went.


## Why is the total deduped data report an estimate?

At the moment duperemove can detect that some underlying extents are
shared with other files, but it can not resolve which files those
extents are shared with.

Imagine duperemove is examing a series of files and it notes a shared
data region in one of them. That data could be shared with a file
outside of the series. Since duperemove can't resolve that information
it will account the shared data against our dedupe operation while in
reality, the kernel might deduplicate it further for us.
