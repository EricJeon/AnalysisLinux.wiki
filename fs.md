# /fs/Makefile
* Used files
default : 
* open.o 
* read_write.o 
* file_table.o 
* super.o 
* char_dev.o 
* stat.o 
* exec.o 
* pipe.o 
* namei.o 
* fcntl.o 
* ioctl.o 
* readdir.o 
* select.o 
* fifo.o 
* dcache.o 
* inode.o  
* attr.o 
* bad_inode.o 
* file.o 
* filesystems.o 
* namespace.o 
* seq_file.o 
* xattr.o 
* libfs.o 
* fs-writeback.o 
* pnode.o 
* drop_caches.o 
* splice.o * sync.o utimes.o stack.o fs_struct.o statfs.o
CONFIG_BLOCK  buffer.o bio.o block_dev.o direct-io.o mpage.o ioprio.o
1. obj-$(CONFIG_PROC_FS) += proc_namespace.o
 25 obj-y                           += notify/
 26 obj-$(CONFIG_EPOLL)             += eventpoll.o
 27 obj-$(CONFIG_ANON_INODES)       += anon_inodes.o
 28 obj-$(CONFIG_SIGNALFD)          += signalfd.o
 29 obj-$(CONFIG_TIMERFD)           += timerfd.o
 30 obj-$(CONFIG_EVENTFD)           += eventfd.o
 31 obj-$(CONFIG_AIO)               += aio.o
 32 obj-$(CONFIG_FILE_LOCKING)      += locks.o
9 obj-y                           += binfmt_script.o
 40 
 41 obj-$(CONFIG_BINFMT_ELF)        += binfmt_elf.o
obj-$(CONFIG_NFS_COMMON)        += nfs_common/

 54 obj-y                           += quota/
 55 
 56 obj-$(CONFIG_PROC_FS)           += proc/
 57 obj-$(CONFIG_SYSFS)             += sysfs/


 obj-y                           += devpts/
 obj-y                           += ramfs/
obj-$(CONFIG_FAT_FS)            += fat/
 75 obj-$(CONFIG_SQUASHFS)          += squashfs/
obj-$(CONFIG_ISO9660_FS)        += isofs/
 87 obj-$(CONFIG_NFS_FS)            += nfs/
 88 obj-$(CONFIG_EXPORTFS)          += exportfs/

 90 obj-$(CONFIG_LOCKD)             += lockd/
 91 obj-$(CONFIG_NLS)               += nls/

107 obj-$(CONFIG_FUSE_FS)           += fuse/
108 obj-$(CONFIG_UDF_FS)            += udf/
112 obj-$(CONFIG_XFS_FS)            += xfs/

124 obj-y                           += exofs/





