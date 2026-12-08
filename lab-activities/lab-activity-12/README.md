### Embedded Systems and IoT - ISI LT - a.y. 2026/2027

## Lab Activity #12 - 20261209

v. 1.0.0-20261209

**Working with ESP in an IoT Perspective**

- Sending/Receiving data using **HTTP**
  - [About the HTTP protocol](https://en.wikipedia.org/wiki/HTTP)
  - Library: `HTTPClient`] - part of the [`arduino-esp32`](https://github.com/espressif/arduino-esp32/tree/master) libray 
  - Repo examples
    - simple `GET`: `esp32/esp-http-get`
    - full client/server REST-based example
      - ESP32 side: `esp32/esp-http-get-json-basic`, `esp32/esp-http-post-json-basic`
      - Java server: `java/http-backend`
- Using *tunnelling* tools
  - if both client and service are connected to the same LAN, with no firewalls or port blocked, no problem. if instead the server/service has not a public IP (e.g. being connected to a hotspot – smartphone + Tethering), then we need to use a [tool for tunnelling](https://alternativeto.net/software/ngrok/). An example is [ngrok](http://ngrok.com). 
  
  - Getting started with `ngrok`
    - Sign up for free to get an authtoken 
    - [Download/install](https://ngrok.com/download) the CLI app
    - Config your authtoken by issuing:  
      `ngrok config add-authtoken <your-authtoken>`
    - Launch `ngrok`, specifying the web protocol to use (http or https) 
      - default is https, to force http the option `–scheme http` must be used 
  - Example: setting up a public IP address reachable through http, forwarding to a local http server on port 8080: 
    
    `ngrok http 8080 --scheme http,https`
        
    where `8080` is the local port where we want to forward the stream

     





