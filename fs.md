# /fs/Makefile
### default : 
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
* splice.o 
* sync.o 
* utimes.o 
* stack.o 
* fs_struct.o 
* statfs.o

* notify/
* binfmt_script.o
* quota/
* devpts/
* ramfs/
* exofs/

### with CONFIG_BLOCK
* **buffer.o**
* **bio.o**
* **block_dev.o** 
* direct-io.o 
* mpage.o 
* ioprio.o

### with specific config
* $(CONFIG_PROC_FS) += proc_namespace.o
* $(CONFIG_EPOLL)             += eventpoll.o
* $(CONFIG_ANON_INODES)       += anon_inodes.o
* $(CONFIG_SIGNALFD)          += signalfd.o
* $(CONFIG_TIMERFD)           += timerfd.o
* $(CONFIG_EVENTFD)           += eventfd.o
* $(CONFIG_AIO)               += aio.o
* $(CONFIG_FILE_LOCKING)      += locks.o
* $(CONFIG_BINFMT_ELF)        += binfmt_elf.o
* $(CONFIG_NFS_COMMON)        += nfs_common/
* $(CONFIG_PROC_FS)           += proc/
* $(CONFIG_SYSFS)             += sysfs/
* $(CONFIG_FAT_FS)            += fat/
* $(CONFIG_SQUASHFS)          += squashfs/
* $(CONFIG_ISO9660_FS)        += isofs/
* $(CONFIG_NFS_FS)            += nfs/
* $(CONFIG_EXPORTFS)          += exportfs/
* $(CONFIG_LOCKD)             += lockd/
* $(CONFIG_NLS)               += nls/
* $(CONFIG_FUSE_FS)           += fuse/
* $(CONFIG_UDF_FS)            += udf/
* $(CONFIG_XFS_FS)            += xfs/







