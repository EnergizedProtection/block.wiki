There are few prerequisites on OS specific setup. You must need to setup them properly to use our services without any issue.

## Windows
### DNS Client Service
> If you use our larger hosts pack on Windows, you need to disable the DNS Client Service first, in order to get no lag or freezing internet issue. 
#### Here is how to enable/disable the DNS Client Service -
- Click on `Start Menu` icon and type `regedit`.
- Open up the `Registry Editor` service.
- Now navigate the following path `HKEY_LOCAL_MACHINE` > `SYSTEM` > `CurrentControlSet` > `Services` > `Dnscache`.
- Just click on `Dnscache`, you don't need to expand.
- Double click on the `Start` DWORD to modify its value.
- In **_Value data_** type `2`(Enable)/`3`(Manual)/`4`(Disable) DNS Client Service.
- Reboot your PC once.

## Magisk
### Systemless Hosts
> Enable systemless hosts to experience hosts modifying wihtout rebooting everytime.
#### Enable the systemless hosts in `Magisk Manager` > `Settings` > tap `Systemless hosts` and reboot.

### Busybox
> Magisk users below v20.4 must need to install the Busybox for Android NDK module first, to use our Energized Protection Magisk Module.
#### Magisk 20.4+ users won't have to use any separate busybox. Our module will use the default built-in busybox of Magisk.
#### Magisk 20.0 - 20.3 users must need to download the `Busybox for Android NDK` module from `Magisk Manager` > `Download`.
