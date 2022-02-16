# Boot
When power button is pressed, it turns on the computer and loads BIOS.
BIOS recognizes all the hardware and initializes firmware and set up
hardware to use and runs POST.
## Windows Boot Manager
When POST is completed, BIOS loads operating system or bootloader kernel. 
Windows Boot Manager is a bootloader. It looks for Windows installed on
hard drive. If it founds multiple bootable partitions it gave you to
select which one to boot. If it founds only one, it will boot from it.  
As you know, Windows PE has a [boot.wim]() file. Windows Boot Manager will
find it, initialize [RAM-disk]() and extract boot.wim to RAM-disk.
## Windows OS Loader
Windows OS Loader loads Windows from files extracted on RAM-disk.
# When boot process ends
When entire process is completed successfully, CookieOS Inicialization
process will begin.
## Initialization
This is a process of CookieOS initialization. It does some basic steps
such as [creating an user]() and [copying from data partition]() etc.
When process finish, user will be [logged in]() to Windows and then
configuration process begins.
## Configuration
This process configures a live system. This will do few actions:
Install [drivers](), [bluetooth support](), [restore base information]()
etc.