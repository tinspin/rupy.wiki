<font color='red'><b><i>NEW</i></b></font> [Fuse](https://github.com/tinspin/fuse) is an example of ROOT on rupy.

This requires latest [rupy](http://rupy.se/rupy.zip) in hosted mode.

***

<b>Update Nov 2016</b>: So after a week of production running I have a few pointers to how well ROOT works and a few gotchas:

- Performance is stellar. This thing can handle many tens of thousands of updates per second over a 3x AWS T2 Micro node intercontinental cluster.
- Extremely stable, not a single failure after 3 million distributed saves across the planet.
- Bandwidth is ok. (since it's free on AWS, might be a gotcha on Google Cloud)
- Disk space used is very large, for our project ~50KB per user... you need large disks.
- You need to use tar to backup/rebuild nodes, it preserves hard links.
- The upshots from the disk space requirements are failure resistance (100% read uptime), simplicity (development and maintenance), runtime speed and scalability (globally distributed load balancing) and gzip 100x compress-ability for backup/recovery.

<b>Update Feb 2017</b>: Now you can change disk-size "without stopping" (don't know about that, but I'm sure it resizes properly if you reboot) an instance on AWS: https://aws.amazon.com/blogs/aws/amazon-ebs-update-new-elastic-volumes-change-everything/

<b>Update Jul 2017</b>: You need to configure your file system with alot of inodes if you can, in our setup the default inode ratio is 4x to big (at 7GB data we ran out of inodes on a 30GB disk with ~2 million inodes) so either you need oversized disks or you need to fiddle with partitioning/creating/mounting your own filesystem. Also blocks might be better at 1024 bytes.

<b>Update Nov 2017</b>: On GCE follow this tutorial for setting up a disk with small ext4 file type and mount that as the app/ folder: http://clouds.freeideas.cz/subdom/clouds/2016/04/26/format-and-mount-new-persistent-disk/

You just have to add the type to one command: sudo mkfs.ext4 <b>-T small</b> and once the folder is mounted verify the inode count with df -i.

Edit: with more experience you should use these settings: mkfs.ext4 -b 1024 -i 2048 -I 128 because you need more inodes, this will waste alot more data in storing the inode table but better safe than sorry (better run out of disk that can be used, than run out of inodes and pay for disk space you cannot use!)

***

For true redundancy you need to use some custom cluster database since we [host](http://host.rupy.se) across multiple colocations!
Ordinary databases are not secure or redundant in a distributed cluster environment out of the box, but most of all:

> _Database clients don't use async HTTP; you can't scale them across continents._

On the other hand modern file systems can now index (ext4) and async is becoming common place; See the entry on [FUSE](https://github.com/tinspin/rupy/wiki/Fuse) to learn more on how you can scale any [µSOA](https://github.com/tinspin/rupy/wiki/Process) cluster with async HTTP.

ROOT takes a little bit from all NoSQL databases: document, key-value and graph; It's basically a key-value (**_node_**) store (Base58-JSON) with indexing (**_sort_**) on custom fields (including full word search) and graph relationships between the nodes, both simple (**_link_**) and multiple (**_meta_**) with mirroring (**_echo_**).

The JSON objects are stored as a plain file (symbolic hard link for indexes). The simple relations and full word search are just binary files with lists of longs (the hashed Base58 key). The multiple relations are nested folders and files with plain JSON; which allows for both cross reference data and tree structures.

Simple and powerful; in line with both _NoMoore's_ and _Murphy's_ laws.

<font color='red'>_Try the current version:</font> [root.rupy.se](http://root.rupy.se)_

TODO:

  1. ~~new [async](http://root.rupy.se/code) client~~
  1. ~~_edit node_~~
  1. ~~_sort node_ text index~~
  1. ~~_link node_ relation graph~~
  1. ~~_find node_ full text search~~
  1. ~~pagination in lists~~
  1. ~~add multiple relations~~
  1. optimize full word search
  1. _drop node_ & ~~_tear meta_~~
  1. add trie to word index (move to meta?)
  1. add merkle to link index (100% write uptime consensus)

Source: [User](http://root.rupy.se/code?path=/User.java), [Root](http://root.rupy.se/code?path=/Root.java)