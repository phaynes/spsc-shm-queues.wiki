Welcome to the spsc-shm-queues wiki!


## Setting up RAM disks. 
### MacOS 
The following line creates a RAM disk on a Mac
```bash
diskutil erasevolume HFS+ 'ram-disk' `hdiutil attach -nobrowse -nomount ram://2097152`
```