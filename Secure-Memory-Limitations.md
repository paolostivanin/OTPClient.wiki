On Ubuntu 16.04 (and maybe other distro), the `memlock` default value is very low (`64 KB`, you can check that from the terminal using `ulimit -l`).

If you are going to store more than ~200 tokens, **each one** using long label **and** issuer (64 chars each) **and** a very long secret (96 chars), then you must have to increase that limit.
To do that, please follow these steps:
* create a file called, for example, `/etc/security/limits.d/memlock.conf` and add the following text:
```
* soft memlock unlimited
* hard memlock unlimited
```
* append to the file `/etc/pam.d/common-session` (could be another file on another distro):
```
session required pam_limits.so
```
reboot the system.