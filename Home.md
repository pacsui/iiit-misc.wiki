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

This contains basic HomeAssistant docker configuration files for internal Home assistant instance, now maintained by [@vaibhavnaware01](https://github.com/vaibhavnaware01)

## [persistant-scripts](https://github.com/itspacchu/iiit-misc/tree/main/persistant-scripts)

> Persistant scripts are hosted on ```athena@ha.local``` as unit files ```/etc/systemd/system/```

This consists of some running process scripts to keep misc things running 

-  [fanhandler.py](https://github.com/itspacchu/iiit-misc/blob/main/persistant-scripts/fanhandler.py) is no longer being used as a better implementation has been built natively by sudha
- [onem2m_WLED.py](https://github.com/itspacchu/iiit-misc/blob/main/persistant-scripts/onem2m_WLED.py) is used to control WLED setup for the main-lab TV, This deals with setting color palette based on data coming from onem2m server.



## [esp_config](https://github.com/itspacchu/iiit-misc/tree/main/esp_config)

> esphome config is preset by ESPhome when Home Assistant is paired with ESPhome

ESP Config is configuration files for ESPhome, 
- [aux-lab-fan-back.yaml](https://github.com/itspacchu/iiit-misc/blob/main/esp_config/aux-lab-fan-back.yaml) : lab-2 second fan controller
- [aux-lab-solder-lights.yaml](https://github.com/itspacchu/iiit-misc/blob/main/esp_config/aux-lab-solder-lights.yaml) : Soldering station lights relay controller
- [aux-lab.yaml](https://github.com/itspacchu/iiit-misc/blob/main/esp_config/aux-lab.yaml) : lab-2 lights/fan combined controller
- [main-lab.yaml](https://github.com/itspacchu/iiit-misc/blob/main/esp_config/main-lab.yaml) : lab-1 lights/fan combined controller


## Servers

Basic flask servers for Godot Projects in SmartCityResearchLab. Both the servers have discord webhooks which send data to logging server channel, So consider replacing the ```DISCORD_WEBHOOK_URL / WEBHOOK_URL``` with the url from your server for re-hosting.

**Server link:** https://discord.gg/juWFUNubzr

![image](https://user-images.githubusercontent.com/37984032/211151389-1fc79673-c243-4484-9b8f-aabba654fd51.png)


For IP tracking use the following nginx headers for IP proxy through.
> nginx.conf
```nginx
...
location / {
proxy_set_header   Host                 $host;
proxy_set_header   X-Real-IP            $remote_addr;
proxy_set_header   X-Forwarded-For      $proxy_add_x_forwarded_for;
proxy_set_header   X-Forwarded-Proto    $scheme;
proxy_pass http://0.0.0.0:8123;
}
...
```

### ```Servers/proxy_onem2m/```

Proxy onem2m is the proxy server behind [Grace Dashboard project](https://github.com/itspacchu/3d-dashboard),
all it does is to replace ```onem2m.iiit.prashantnook.in``` with ```onem2m.iiit.ac.in``` and sends request to main iiit onem2m server.

> ![image](https://user-images.githubusercontent.com/37984032/211151664-268d6cb8-9694-4a68-9208-d18ce83e5b78.png)

Since Grace Dashboard is a Web Game which does HTTP requests from proxy_onem2m server, CORS have to be allowed for this to work.
For the test server these headers are enabled ```https://onem2m.iiit.prashantnook.in```

>nginx.conf
```nginx
...
add_header 'Cross-Origin-Embedder-Policy' 'require-corp';
add_header 'Cross-Origin-Opener-Policy' 'same-origin';
add_header 'Access-Control-Allow-Origin' '*';
...
```


### ```/Servers/apiserver```
Api server is for the [NodeWrangler project](https://gitlab.com/scrc-iiit/NodeWrangler) ( Dodag mesh generation tool written in Godot ).
Hosted version of this server is at ```https://wisun.api.prashantnook.in```.

The purpose of this server is to deliver the adj-matrix required by [NodeWrangler](https://gitlab.com/scrc-iiit/NodeWrangler) to generate its nodes.

This server enables ```POST /update``` endpoint for posting node adj matrix changes [ add, rm, rst ] parameters along with basic authentication ( Use this server only on HTTPS due to very barebone basic auth system )

#### Examples

[Github Gist](https://gist.github.com/itspacchu/59f73ac294bf33f6d051059e635f32ae)

```py
API_URL = "wisun.iiit.prashantnook.in/update"
PASSWORD = "すずめの戸締まり" # use the actual password lol
headers = {
        "Content-Type": "application/json"
}
data = {
        "nodeA":nodeA,
        "nodeB":nodeB,
        "contype":contype,
        "key":base64.b64encode(PASSWORD.encode('ascii')).decode('ascii')
}
ret = requests.post(url=API_URL,headers=headers,data=json.dumps(data)).text
# returns success if data is uploaded successfully
```

> ![image](https://user-images.githubusercontent.com/37984032/211151693-da5d674d-b29e-4d89-a9aa-9ef02cfe4510.png)
