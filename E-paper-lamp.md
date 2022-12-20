## Components Information

The main things driving this E-paper display include a [Raspberry Pi 4](https://in.element14.com/buy-raspberry-pi) paired with an [Waveshare generic Epaper driver board](https://www.waveshare.com/e-paper-driver-hat.htm)

### Store links
- [Waveshare Universal Raspberry Pi Hat](https://www.waveshare.com/e-paper-driver-hat.htm)
- [Waveshare 7inch Red Black White Raw Epaper Panel](https://www.waveshare.com/product/displays/e-paper/epaper-1/7.5inch-e-paper-b.htm?___SID=U)
- [Raspberry pi 4](https://robu.in/product/raspberry-pi-4-model-b-with-4-gb-ram/)

## Usage

### Steps
- [Raspbian Setup](https://github.com/itspacchu/iiit-misc/wiki/_new#raspbian-setup)
- [SPI Setup](https://github.com/itspacchu/iiit-misc/wiki/_new#spi-setup)
- [epd drivers setup](https://github.com/itspacchu/iiit-misc/wiki/_new#epd-drivers-setup)
- [Cloning the project](https://github.com/itspacchu/iiit-misc/wiki/_new#cloning-the-project)
- [Running the project](https://github.com/itspacchu/iiit-misc/wiki/_new#running-the-project)


#### Raspbian Setup

Flash a generic [Rasbian image](https://www.raspberrypi.com/software/operating-systems/) from official raspberry pi.
Consider following the official [Documentation](https://www.raspberrypi.com/documentation/computers/getting-started.html)
This is how I set up a base installation of raspbian lite.

```bash
tar -xvf 2022-09-22-raspios-bullseye-armhf-lite.img
dd if=2022-09-22-raspios-bullseye-armhf-lite.img of=/dev/<sdcard> status=progress
```
Mount back the sdcard add a file named ssh to enable ssh connectivity.
```bash
touch ssh
```
After using default credentials to ssh into the pi
```ssh pi@192.168.1.164``` (Wired connection)

### SPI setup

Setting up SPI in raspbian is straight forward

```bash
sudo nano /boot/config.txt
```
Add ```dtparm=spi=on``` and reboot.


### EPD Drivers setup
A [Waveshare user manual](https://www.waveshare.com/w/upload/1/13/2.13inch_e-Paper_D_user_manual_en.pdf) has been provided by waveshare

Use the [official documentation](https://www.waveshare.com/wiki/E-Paper_Driver_HAT) to setup EPD drivers on Raspberry pi.
The official [Waveshare/e-paper](https://github.com/waveshare/e-Paper/) Repo consists of the drivers and examples for driving the epaper display.

### Cloning Project

Clone this repo 
```git clone https://github.com/itspacchu/iiit-misc/```

Navigate into ```./e-paper``` folder to locate all the folders required for this project to run.

[paco.py](https://github.com/itspacchu/iiit-misc/blob/main/epaper_lamp/paco.py) is the main executable to start the project. This takes care of starting the flask server for generating the UI, Chrome cli rendering and processing for the epaper lamp.

```python
# Settings

CONTRAST = 250
SLEEP_TIME = 1200 #seconds
```
Consider changing these settings for their respective actions of changing contrast of display or how often the display is refreshed.
> Beware of refreshing under direct sunlight as it may damage the display 

To change how UI looks you can edit the html files here [templates](https://github.com/itspacchu/iiit-misc/tree/main/epaper_lamp/templates).

The flask server config files lie here [server.py](https://github.com/itspacchu/iiit-misc/blob/main/epaper_lamp/server.py).
This contains the list for the Node location. This uses my [onem2m.py](https://github.com/itspacchu/iiit-misc/blob/main/epaper_lamp/onem2m.py)

```python
import onem2m
aqi_node = onem2m.AirQuality("AE-AQ","AQ-AD95-00").getData()
solar_node = onem2m.SolarNode("AE-SL","SL-VN03-00").getData()
water_node = onem2m.WaterQuality("AE-WM/WM-WD","WM-WD-PH02-00").getData()
water_flow = onem2m.WaterFlow("AE-WM/WM-WF","WM-WF-PH03-02").getData()
```
> Beware this onem2m.py have hard coded labels which might change in future, Consider using ```rcn=4``` parameter to fetch labels and data at once

The [web rendering](https://prashantnook.in/post/e-paper-kiosk/#web-rendering) to image is done with help of chromium engine. To install chromium engine you can directly install it with
```sudo apt install chromium```

The processing of these images including ones from the camera are done with the help of Python's Imaging Library, which can be installed from 
```pip3 install pillow```

Camera streaming is done with the help of [MJPEG Streamer](https://github.com/arkhipenko/esp32-cam-mjpeg) and are saved with the help of VLC.
```bash
vlc -I dummy http://192.168.1.164:8080/?action=stream --video-filter=scene --vout=dummy --scene-format=jpg --scene-ratio=100 --scene-prefix=capture  --scene-replace --scene-path=$(pwd)/frames ls
```

Text to speech synthesis is done using [google-speech](https://pypi.org/project/google-speech/) library.
```pip3 install google-speech```


### Running the project

To run this project simply run
```python3 paco.py```

To add it in a systemd process simply copy the ```epaper.service``` to ```/etc/systemd/system/``` and start the service
[epaper.service](https://github.com/itspacchu/iiit-misc/blob/main/epaper_lamp/epaper.service)
```bash
sudo systemctl enable epaper
sudo systemctl start epaper

# verify the service
sudo systemctl status epaper
```
