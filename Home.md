Welcome to the Embedded-Linux-for-Raspberry-Pi-using-Dockerfile wiki!

I shall Add details here for how to compile linux for Raspberry Pi

The Raspberry Pi 4 pinout:

<img src='https://github.com/akhodeir/Embedded-Linux-using-Dockerfile/blob/main/USB_to_TTL/gpios-diagram-939x528.png' width='400'>


Connections:

<img src='https://github.com/akhodeir/Embedded-Linux-using-Dockerfile/blob/main/USB_to_TTL/rpi_ftdi_uart_serial_console-755x1024.jpg' width='400'>


commands used : 

minicom --device /dev/ttyUSB0 --baudrate 115200



maybe : 
lsusb
sudo modprobe usbserial vendor=0x0403 vendor=0x6001
dmesg <-- the device shall TTL appear here