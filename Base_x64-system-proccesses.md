# Boot
When power button is pressed, it turns on the computer and loads BIOS.
BIOS recognizes all the hardware and initializes firmware and set up
hardware to use and runs POST.
## Windows Boot Manager
When POST is completed, BIOS loads operating system or bootloader kernel. 
Windows Boot Manager is a bootloader. It looks for Windows installed on
hard drive. If it founds multiple bootable partitions it gave you to
select which one to boot. If it founds only one, it