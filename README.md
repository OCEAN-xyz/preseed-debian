### Debian preseed repo for DATUM box

This image takes care of installing [Debian trixie](https://www.debian.org) automatically alongside Bitcoin Core and DATUM Gateway directly from the OCEAN APT repository.
The behavior of the installer is to automatically select the biggest disk.
The default user is `box` and the password is `datumbox` (It will automatically ask you to change it upon first login).

The installation will automatically update itself via `unattended-upgrades` but it will **not** restart the services and the device automatically to avoid downtimes.
You will have to restart it from time to time to apply the updates (including the security fixes). 


Depedency:
```
sudo apt install -y xorriso wget gzip apt-utils cpio curl
```

Build:
```
./build.sh [args]
```

`-a <bitcoin address>` if set, this address will be automatically configured as `pool_address` for DATUM Gateway

`-c [amd64/arm64]` required, specify which CPU architecture that should be built.

`-s "<SSH pubkey>"` if set, this public key will be allowed for ssh connections for the `box` user. Password login will be disabled.

You can clean the build files with:
```
./build.sh clean
```