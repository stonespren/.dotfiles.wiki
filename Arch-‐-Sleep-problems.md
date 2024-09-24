Sometimes Arch gets stuck on a black screen when trying to wake from sleep. If that happens, you can try adding this to /etc/systemd/sleep.conf.d/disable-sleep.conf:
```
[Sleep]
AllowSuspend=no
AllowHibernation=no
AllowHybridSleep=no
AllowSuspendThenHibernate=no
```