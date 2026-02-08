# libgpiod2 & libgpiod-dev Installation (Version 1.x)

Some SDR and GPIO-based applications require **libgpiod v1.x**.
Newer Linux distributions ship **libgpiod v2.x** by default, which is
**not compatible** with older GPIO APIs.

---

## Remove existing versions

```bash
sudo apt remove --purge libgpiod-dev -y
sudo apt autoremove -y
```

## Check current version
```bash
apt policy libgpiod-dev
```

## Temporarily add the Bullseye repository
```bash
echo "deb http://deb.debian.org/debian bullseye main" \
| sudo tee /etc/apt/sources.list.d/bullseye.list
sudo apt update -y
```
## Show available versions
```bash
apt-cache madison libgpiod-dev
```

## Install libgpiod-dev v1.6.2-1 explicitly
```bash
sudo apt install libgpiod-dev=1.6.2-1 -y
```

If the installation of version 1.6.2-1 fails, version 1.6.3-1+b3 can also be used. 
```bash
sudo apt install libgpiod-dev=1.6.3-1+b3 -y
```

## Prevent automatic upgrades
```bash
sudo apt-mark hold libgpiod-dev
```

## Configure APT pinning
```bash
echo \
"Package: libgpiod2 libgpiod-dev
Pin: version 1.*
Pin-Priority: 1001" \
| sudo tee /etc/apt/preferences.d/libgpiod
```

## Remove Bullseye repository
```bash
sudo rm /etc/apt/sources.list.d/bullseye.list
sudo apt update -y
```
## Verify installation
```bash
apt list --installed | grep gpiod
```