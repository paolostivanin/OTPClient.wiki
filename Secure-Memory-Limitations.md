On Ubuntu 16.04, openSUSE Leap 15 and probably other distro, the `memlock` default value is very low (`64 KB`, you can check that from the terminal using `ulimit -l`).

If you are going to store more than ~150 tokens, **each one** using long label **and** issuer (64 chars each) **and** a very long secret (96 chars), then you must have to increase that limit.
To do that, please follow these steps:
* create a file called, for example, `/etc/security/limits.d/memlock.conf` and add the following text:
```
* soft memlock unlimited
* hard memlock unlimited
```
* if `pam_limits` is not already there (`grep -rni pam_limits /etc/pam.d/`) append to the file `/etc/pam.d/common-session` the following text:
```
session required pam_limits.so
```
reboot the system and now `ulimit -l` should show you `unlimited`.