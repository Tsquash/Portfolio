# Air Quality Monitor

**[View on GitHub](https://github.com/Tsquash/AirQualityMonitor)**

Air quality monitor is an embedded IoT device I designed in 2025 to measure and display indoor air quality metrics. The onboard ESP32C6 allows the data to be sent via Matter over WiFi to integrate with the user's smart home. The device is capable of measuring CO2, VOCs, NOx events, temperature, and relative humidity. Measured values, along with the current date and time, are shown on an e-paper display, and updated once per minute on the minute. This is done via an onboard RTC with battery backup, and periodic NTP sync. Time is set automatically from WiFi credentials available after Matter commissioning, and timezone is set automatically from the `https://ipapi.co/utc_offset/` API. 

![Air quality monitor displaying current time and readings](operation.jpeg)

I also designed a companion device, named `particle`, that sends particulate matter data (PM1, PM2.5, PM10) to the AQM over BLE. The AQM then sends the data in its same Matter air quality cluster so that it can be used in a smart home just like the other air quality metrics.

![AQM linking with particle](link.jpeg)

The aesthetics of the two devices were designed to complement each other while still being unique. Both devices are small, sleek, fitted with e-paper screens, and look great in any desk setup.

![Back face of AQM](back.jpeg)

Looking at the back, the PCB is visible through the frosted acrylic. At the top you see the sensors sitting in their cutouts, and at the bottom the USB-C port and 3D printed feet are visible. Looking through the acrylic you can faintly see the supporting circuitry for the e-paper and the MCU. 