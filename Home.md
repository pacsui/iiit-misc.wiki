Welcome to the iiit-misc wiki!

This page consists of projects and their corresponding docs in building/deploying those projects.
Due to lack of permission for not being part of iiit organisation the repository contains multiple projects paired in folders.


## E-paper Lamp

> A written blog post [E Paper Kiosk | Prashant's Nook](https://prashantnook.in/post/e-paper-kiosk/)

This project involves the smart lamp post present outside the living lab entrance.

[Epaper documentation](https://github.com/itspacchu/iiit-misc/wiki/E-paper-lamp)

### Table of contents:

- [Raspbian Setup](https://github.com/itspacchu/iiit-misc/wiki/_new#raspbian-setup)
- [SPI Setup](https://github.com/itspacchu/iiit-misc/wiki/_new#spi-setup)
- [epd drivers setup](https://github.com/itspacchu/iiit-misc/wiki/_new#epd-drivers-setup)
- [Cloning the project](https://github.com/itspacchu/iiit-misc/wiki/_new#cloning-the-project)
- [Running the project](https://github.com/itspacchu/iiit-misc/wiki/_new#running-the-project)



## Home Assistant Configuration
> this has been moved to the iiit smart city organisation [ha_config](https://github.com/smartcityresearch/SCRC_HomeAssistance/tree/config/ha_config) Follow the documentation over.

This contains basic HomeAssistant docker configuration files for internal Home assistant instance.

## [persistant-scripts](https://github.com/itspacchu/iiit-misc/tree/main/persistant-scripts)

This consists of some systemd process scripts to keep misc things running 

-  [fanhandler.py](https://github.com/itspacchu/iiit-misc/blob/main/persistant-scripts/fanhandler.py) is no longer being used as a better implementation has been built natively by sudha
- [onem2m_WLED.py](https://github.com/itspacchu/iiit-misc/blob/main/persistant-scripts/onem2m_WLED.py) is used to control WLED setup for the main-lab TV, This deals with setting color palette based on data coming from onem2m server.

## [esp_config](https://github.com/itspacchu/iiit-misc/tree/main/esp_config)

ESP Config is configuration files for ESPhome, 
- [aux-lab-fan-back.yaml](https://github.com/itspacchu/iiit-misc/blob/main/esp_config/aux-lab-fan-back.yaml) : lab-2 second fan controller
- [aux-lab-solder-lights.yaml](https://github.com/itspacchu/iiit-misc/blob/main/esp_config/aux-lab-solder-lights.yaml) : Soldering station lights relay controller
- [aux-lab.yaml](https://github.com/itspacchu/iiit-misc/blob/main/esp_config/aux-lab.yaml) : lab-2 lights/fan combined controller
- [main-lab.yaml](https://github.com/itspacchu/iiit-misc/blob/main/esp_config/main-lab.yaml) : lab-1 lights/fan combined controller