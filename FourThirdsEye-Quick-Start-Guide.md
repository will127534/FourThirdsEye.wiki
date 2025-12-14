# FourThirdsEye Quick Start Guide

This quick start guide will help you set up and start using your FourThirdsEye camera board for Raspberry Pi. Please follow the steps outlined below to set up and start using your camera board.  
The following guide is assuming your are running [Raspberry Pi OS](https://www.raspberrypi.com/software/) based on bookworm.

## 1. Verify Hardware Compatibility

Make sure you are using either RPI5 board or your Raspberry Pi Compute Module 4 board has a 22-pin FPC connector with the same pinout as the Raspberry Pi Compute Module 4 IO Board's CAM1 port.

## 2. Assemble the Hardware

2.a Attach the FourThirdsEye camera board to the Raspberry Pi board using the 22-pin FPC connector to CAM1 connector. The FPC contact should face up rather then down. [Check FPC Guide here](https://github.com/will127534/FourThirdsEye/wiki/How-to-connect-the-FPC-connector)  
2.b Ensure that the camera board is securely connected and that the pins are properly aligned.  
2.c The result should look like the following:  
![_DSC8046](https://github.com/user-attachments/assets/11633bcb-2289-476c-872c-bd540bac26e6)

## 3. Set Up the Operating System

3.a Download and flash the latest 64bit Raspberry Pi OS for your board.
3.b Insert the microSD card (with the flashed OS) into your Raspberry Pi board.

## 4. Power Up the Raspberry Pi
Connect your Raspberry Pi Compute Module 4 board or Raspberry Pi 5 to a power source and boot up the operating system.

## 5. Compile and Install the Camera Driver
We need to recompile Libcamera and Libcamera-apps/rpicam-apps so that they recognize the IMX294 sensor. The following steps are similar to the [Libcamera Compile Guide](https://www.raspberrypi.com/documentation/computers/camera_software.html#building-libcamera-and-libcamera-apps), but the repository is changed to a forked version that supports IMX294 (https://github.com/will127534/libcamera).

### 5.a Install the required dependencies:  

`sudo apt install -y libboost-dev libgnutls28-dev openssl libtiff5-dev pybind11-dev qtbase5-dev libqt5core5a libqt5gui5 libqt5widgets5 meson cmake python3-yaml python3-ply python3-dev python3-jinja2`  

### 5.b Install forked Libcamera:  
```
cd ~  
git clone https://github.com/will127534/libcamera.git  
cd libcamera  
meson setup build --buildtype=release -Dpipelines=rpi/vc4,rpi/pisp -Dipas=rpi/vc4,rpi/pisp -Dv4l2=enabled -Dgstreamer=disabled -Dtest=false -Dlc-compliance=disabled -Dcam=disabled -Dqcam=disabled -Ddocumentation=disabled -Dpycamera=enabled -Dwrap_mode=forcefallback  
ninja -C build  
sudo ninja -C build install  
```

### 5.c Install forked libcamera-apps:  
```
sudo apt install -y cmake libboost-program-options-dev libdrm-dev libexif-dev libepoxy-dev libjpeg-dev libtiff5-dev libpng-dev meson ninja-build libavcodec-dev libavdevice-dev libavformat-dev libswresample-dev
cd ~  
git clone https://github.com/will127534/rpicam-apps.git --branch stable
cd rpicam-apps
```
For Raspberry Pi OS:  
`meson setup build -Denable_libav=enabled -Denable_drm=enabled -Denable_egl=enabled -Denable_qt=enabled -Denable_opencv=disabled -Denable_tflite=disabled`  
For Raspberry Pi OS Lite:  
`meson setup build -Denable_libav=disabled -Denable_drm=enabled -Denable_egl=disabled -Denable_qt=disabled -Denable_opencv=disabled -Denable_tflite=disabled`  

Continuing with
```
meson compile -C build  
sudo meson install -C build  
sudo ldconfig 
```

### 5.d Install v4l2-subdevice Drivers

First, install the necessary tools (`linux-headers`, `dkms`, and `git`):  
```bash 
sudo apt install -y dkms git
```
Notes: If you are using Raspberry Pi OS release earlier then Trixie  (Released on 2025/10/01):  

```bash 
sudo apt install -y linux-headers dkms git
```

Clone the repository to your local pi and navigate to the cloned directory:
For Kernel 6.6.y (check uname -r output)
```bash
cd ~
git clone https://github.com/will127534/imx294-v4l2-driver.git
cd imx294-v4l2-driver/
```

For kernel 6.12.y, use the branch 6.12.y:  
```bash
cd ~
git clone https://github.com/will127534/imx294-v4l2-driver.git --branch 6.12.y
cd imx294-v4l2-driver/
```


To compile and install the kernel driver, execute the provided installation script:

```bash 
sudo ./setup.sh
```

## 6. Updating the Boot Configuration

Edit the boot configuration file using the following command:

```bash
sudo nano /boot/firmware/config.txt
```

In the opened editor, locate the line containing `camera_auto_detect` and change its value to `0`. Then, add the line `dtoverlay=imx585`. So, it will look like this:

```
camera_auto_detect=0
dtoverlay=imx294
```

After making these changes, save the file and exit the editor.

## 7. Reboot the Raspberry Pi

Run the following command to reboot the Raspberry Pi:

`sudo reboot`

## 8. Test the Camera

Once the Raspberry Pi has rebooted, open a terminal window and run the following command to test the camera:  
`rpicam-still -r -o test.jpg -f -t 0`

If you want to run it through SSH terminal and see the preview on a HDMI monitor like me, you can use:  
`export DISPLAY=:0; rpicam-still -r -o test.jpg -f -t 0`

## 9. Picamera2
One of the issue is that libcamera installed it's python binding to a different location, while the OS has a default package, so we need to remove the one in the system and add our new libcamera python binding to the list.

``` bash
sudo dpkg --remove --force-depends python3-libcamera
echo "/usr/local/lib/aarch64-linux-gnu/python3.13/site-packages" | \
  sudo tee /usr/local/lib/python3.13/dist-packages/local-libcamera.pth
```

Now picamera2 should be working.


## Footnote + Troubleshooting steps:

1. "rpicam-apps only supports the raspberry pi platform"
If you got the "rpicam-apps only supports the raspberry pi platform" error, that can actually mean the driver is not loaded correctly, check if you see the imx294 in dmesg by `dmesg | grep imx294`, you should see some message like:

```
[    0.537054] platform 1f00128000.csi: Fixed dependency cycle(s) with /axi/pcie@120000/rp1/i2c@80000/imx294@1a
[    3.370519] imx294: loading out-of-tree module taints kernel.
[    3.407737] rp1-cfe 1f00128000.csi: found subdevice /axi/pcie@120000/rp1/i2c@80000/imx294@1a
[    4.521637] imx294 4-001a: Device found
[    4.521694] rp1-cfe 1f00128000.csi: Using sensor imx294 4-001a for capture
```

And re-installing the driver + double check the dtoverlay=imx294 should help

2. Kernel header not found
If you are using a non-release version of Raspberry Pi Kernel, it might not be in the kernel-header package and you will need to download it using `rpi-source` [Github](https://github.com/RPi-Distro/rpi-source)

