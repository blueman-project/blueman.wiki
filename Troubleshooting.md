# Troubleshooting blueman

## No adapter or not able to turn on bluetooth

Test if your device is recognized by BlueZ using `bluez-test-adapater list` (BlueZ 4) or `bluetoothctl list` (BlueZ 5).

If not, you either have some hardware killswitch enabled or the device is not supported by the Linux bluetooth stack. To check the later, you can find the hardware ID with `lsusb` or `lspci` depending on the interface to google for it.