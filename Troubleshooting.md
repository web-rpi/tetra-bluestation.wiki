# Troubleshooting

## tetra-bluestation source code cannot be compiled (libgpiod-dev errors)

- Incorrect libgpiod version installed

```bash
apt policy libgpiod-dev
```
✔ Version must be 1.x

## SXceiver not detected by SoapySDR
```bash
SoapySDRUtil --info
SoapySDRUtil --probe
```
- Run sudo ldconfig after installation.<br>
- Verify that libSoapySX.so is installed correctly

## Real-time scheduling errors
```
Operation not permitted
```
✔ Start using:
```bash
sudo chrt 99 ./target/release/tetra-bluestation ./config.toml
```

## Performance issues
```
WARN src/entities/phy/compoinents/rxtxdev_soapysdr.rs:404: Too late to produce TX block XXXXX, skipping X TX blocks
```
- Raspberry Pi 3 is not supported because it has insufficient CPU power.<br>
- Please use a Raspberry Pi 4 or better!