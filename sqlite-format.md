# New file format design

Actually I'd like to move to sqlite for storing hashes. It supports caching, random I/O (obviously), is extensible an a well known project. I don't want to implement most of these features on my own when I can have someone else do it for me :) I will have to dust off my SQL skills.

So we're designing tables here then. I'm thinking the following tables:

* config table: basic key-value for things like
  * format version
  * which hash is used

* subvolumes table: info on btrfs subvolumes
  * subvol id
  * subvol uuid
  * subvol path (from btrfs root)

