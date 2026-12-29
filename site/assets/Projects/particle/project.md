# Particle

**[View on GitHub](https://github.com/Tsquash/particle)**

Particle is an ESP32C6 based particulate matter sensor I designed as a companion to my air quality monitor. It measures PM1.0, PM2.5, and PM10 using a BMV080 sensor, and displays averages each minute on an e-paper display. Unlike many other PM sensors that use active fans, the BMV080 is fanless and therefore has a much longer lifespan! 

![particle displaying PM measurements](operation.jpeg)

Particle can operate on its own in standalone mode, or pair with the air quality monitor over BLE to benefit from the AQM's smart home connection. When paired, it sends its readings to the AQM, which then relays the data via Matter. If a connection is lost between a particle and AQM, it will reconnect automatically as soon as the connection is available again.

The device uses a tiny custom PCB and a e-paper display that shows each measurement alongside a simple air quality indicator. The PCB and enclosure design files, along with the firmware, are available on the GitHub.

![Back view of the particle](back.jpeg)
