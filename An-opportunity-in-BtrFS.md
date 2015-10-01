#`copy_file_range()`
`copy_file_range()` is discussed by Linux kernel which supports copy some ranges of file with one system call.

#`BTRFS_IOC_CLONE` and `BTRFS_IOC_CLONE_RANGE`
BtrFS support `ioctl()` calls for `BTRFS_IOC_CLONE` and `BTRFS_IOC_CLONE_RANGE`.
Both are kinds of `copy_file_range()` and **it simply copy inode information**(or something, I didn't see BtrFS codes yet) from source file to destination file. 
This simplifies read-and-write operation for copy and **reduces I/O operations**. 

##Simple performance evaluation
This is in progress. 