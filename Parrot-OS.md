# install smbclient

on v6

it seems that the package miss some dependencies

```
sudo apt update

sudo apt purge samba-commons

sudo apt purge samba-libs

sudo apt purge libldb2

sudo apt install smbclient
```