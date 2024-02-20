There have been a number of kernel issues / bugs over the years which mergerfs has run into. Here is a list of them for reference and posterity.

## NFS and EIO errors

Over the years some users have reported that while exporting mergerfs via NFS, after significant filesystem activity, not only will the NFS client start returning ESTALE and EIO errors but mergerfs itself would start returning EIO errors. The problem was that no one could reliability reproduce the issue. After a string of reports in late 2023 and early 2024 more investigation was done. While it is unclear why numerous users started reporting the problem the proximate cause was discovered after gaining enough information from users to create a reliable reproduction of the problem.

As of 2024-02-19 the specifics of the issue are yet known but what happens is that the kernel flushes some cached dentries and when queried later FUSE sends a `lookup(nodeid=FUSE_ROOT_ID, name="..")` request to the server (mergerfs). This probably shouldn't be happening as there is no parent to root. No matter what mergerfs responds with it results in the same situation where the kernel then issues a `forget(nodeid=1)` and all future interaction with the mount results in EIO errors.

A workaround, ironically, is disabling FUSE's EXPORT_SUPPORT feature. This flag tells FUSE that the server can understand requests for "." and ".." which (as I understand) is used by FUSE to work around the fact that NFS deals in file handles but FUSE does not. It seems that at least some NFS server/client combinations will work even when this is disabled and the kernel returns ESTALE for certain requests as a reult.

This section will be updated as new information is found.


## Truncated files

This was a bug with mmap and FUSE on 32bit platforms. Should be fixed in all LTS releases.

* https://marc.info/?l=linux-fsdevel&m=155550785230874&w=2


## Crashing on OpenVZ

There is/was a bug in the OpenVZ kernel with regard to how it handles ioctl calls. It was making invalid requests which would lead to crashes due to mergerfs not expecting them.

* https://bugs.openvz.org/browse/OVZ-7145
* https://www.mail-archive.com/devel@openvz.org/msg37096.html


## Really bad mmap performance

There is/was a bug in caching which affects overall performance of mmap through FUSE in Linux 4.x kernels. It is fixed in 4.4.10 and 4.5.4.

* https://lkml.org/lkml/2016/3/16/260
* https://lkml.org/lkml/2016/5/11/59


## Heavy load and memory pressure leads to kernel panic

* https://lkml.org/lkml/2016/9/14/527
* https://lkml.org/lkml/2016/10/4/1
* https://www.theregister.com/2016/10/05/linus_torvalds_admits_buggy_crap_made_it_into_linux_48/
