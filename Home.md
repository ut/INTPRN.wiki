Welcome to the INTPRN wiki!

See the website at https://ut.github.io/INTPRN for more general informations about the project and a basic description of the hardware setup.

Here are some more detailed informations on some aspects of the setup.

### Hardware: Printers

#### [[ZJ 58mm]] Thermal/POS-Printer USB

* Model ZJ-5890T (194mm L x 133mm B x 144mm H)
* Linux [printer driver](http://milantrend.com/POS58linux.zip)
* The PPD will not work with CUPS, use [this alternative PPD](https://github.com/klirichek/zj-58.git) instead

#### Printer paper

[[Thermal paper]] without BPA

### Hardware: Raspi

#### WLAN/WIFI Setup

Follow [Setting WiFi up via the command line](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md) from the raspberry online documentation. 

Basic steps:

* Get a list of available networks via `sudo iwlist wlan0 scan`
* Add network credentials via `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf`

#### Printer testing and printing w/CUPS

* Make sure CUPS is installed and running
* `lptstat -p` for a list a printers 
* `lpr hello.text` for printing the contents of hello.text


