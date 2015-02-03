1. Power down the Raspberry Pi
2. Remove SD Card and insert into a card reader on the backup machine
3. Assuming the SD card is located at `/dev/mmcblk0` run `sudo dd if=/dev/mmcblk0 of=name_of_backup bs=1M`
4. Once the operation is completed, the console will output something similar to  
`15193+1 records in`  
`15193+1 records out`  
`15931539456 bytes (16 GB) copied, 437.887 s, 36.4 MB/s`
