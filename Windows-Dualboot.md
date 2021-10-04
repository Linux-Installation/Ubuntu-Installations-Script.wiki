If you want to use a Dual Boot with Windows and Linux you should configure this in Windows:
* Windows want to overwrite the Boot Manager entry. If you use want to prevent this and use EFI, the windows boot manager entry should be left on the first position of the boot order and deactivated with this command:
`sudo efibootmgr --bootnum 0000 --inactive sudo efibootmgr --bootorder 0000,0002,000C,000D `
* Deactivate Fast Boot / Fast Startup and Hibernation