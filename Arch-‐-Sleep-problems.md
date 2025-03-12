Sometimes Arch gets stuck on a black screen when trying to wake from sleep. If that happens, you can try adding this to /etc/systemd/sleep.conf.d/disable-sleep.conf:
```
[Sleep]
AllowSuspend=no
AllowHibernation=no
AllowHybridSleep=no
AllowSuspendThenHibernate=no
```
Still haven't spent the time to fully fix this. See here for more details: [https://wiki.archlinux.org/title/Power_management/Suspend_and_hibernate#Changing_suspend_method](https://wiki.archlinux.org/title/Power_management/Suspend_and_hibernate#Changing_suspend_method)