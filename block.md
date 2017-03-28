# /block/Makefile
### with CONFIG_BLOCK
* elevator.o 
* blk-core.o 
* blk-tag.o 
* blk-sysfs.o
* blk-flush.o 
* blk-settings.o 
* blk-ioc.o 
* blk-map.o
* blk-exec.o 
* blk-merge.o 
* blk-softirq.o 
* blk-timeout.o 
* blk-iopoll.o 
* blk-lib.o 
* ioctl.o 
* genhd.o 
* scsi_ioctl.o
* partition-generic.o 
* partitions/

### Scheduler
* $(CONFIG_IOSCHED_NOOP)      += noop-iosched.o 
* $(CONFIG_IOSCHED_CFQ)       += cfq-iosched.o

