Here, we will tell you how to install to USB. Before we start, please read [system requirements]().

# Install using Linux
First, you will need to **download [COSIU]()** (**C**ookie**OS I**nstallation **Utitly**). For this is also required any version of Python.  
If You have COSIU downloaded, **open terminall** in download directory and **run**
```bash
sudo python ./cosiu-1.0.-linux.py
```
This will download COSIU console and save it to `/tmp/cookie.cosiu.py` directory and call console.
## [Fetch the image]() and [Setting up partitions]()
**Fetch image** by running
```bash
image-fetch -ver 1 --architecture-x64
```
This will save location to environment variable. Now let`s [set up partitions]().
```bash
part --device /dev/sdb --storage-size 100 --storage-fs fat32
```
> **Be always sure to replace `/dev/sdb` to your USB device. Also remember this will erase all data stored on the USB. You have been warned.**
## Apply image
```bash
apply-image
```
# Configure and exit.
If you are a Linux user, follow instructions [here](). Else, you will need to [edit file manually]().  
After configuring, exit
```bash
exit --save
```