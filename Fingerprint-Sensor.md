Since `fprint` is included in the yadm bootstrap, fingerprint should be ready to go.

### SDDM

To enable fingerprint login with SDDM, check this out: https://wiki.archlinux.org/title/SDDM#Using_a_fingerprint_reader

Basically, in `/etc/pam.d/sddm` add these two lines:
```
auth 			[success=1 new_authtok_reqd=1 default=ignore]  	pam_unix.so try_first_pass likeauth nullok
auth 			sufficient  	pam_fprintd.so
```
It will not unlock KDE Wallet though.

### Firmware update

Follow this guide to update the firmware on a framework:
https://knowledgebase.frame.work/en_us/updating-fingerprint-reader-firmware-on-linux-for-13th-gen-and-amd-ryzen-7040-series-laptops-HJrvxv_za
