
```make ARCH=arm CROSS_COMPILE=... embt2_defconfig```

is your starting point, the resulting dtb is called omap4-epson-embt2ws.dtb

# What works
* IMU in the glasses
* Backlight
* buttons
* USB
* reading of various voltages (esp. VUSB, VBAT)
* WLAN (with firmware files from stock system)

# WIP
* Sound (broken mcbsp clocks, you hear a click, but no data is transferred)
* Bluetooth (initialisation starts, firmware is partially transferred)
* IMU on the control board (strange initialisation problem)

# not started
* display
* separate accelerometer
* Touchpad
