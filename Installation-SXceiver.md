# SXceiver SoapySDR Driver Installation

SXceiver provides a **SoapySDR-compatible driver** for supported hardware.

---

## Install dependencies

```bash
sudo apt-get install -y --no-install-recommends \
  git make g++ cmake \
  libsoapysdr-dev libasound2-dev \
  libgpiod-dev soapysdr-tools python3-soapysdr
```
## Clone and build the driver
```bash
cd ~
git clone https://github.com/tejeez/sxxcvr.git
cd sxxcvr/SoapySX
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
```

## Test the installation
```bash
SoapySDRUtil --probe=driver=sx
```

