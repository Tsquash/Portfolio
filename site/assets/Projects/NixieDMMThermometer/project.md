# Nixie Multimeter Thermometer

**[View on GitHub](https://github.com/Tsquash/NixieDMMThermometer)**

I turned a vintage Bell & Howell Schools digital multimeter into an internet connected thermometer while keeping its original Nixie tube display. An ESP32-C3 fetches the current temperature from OpenWeatherMap and controls a digital potentiometer connected to the meter. The multimeter reads the resistance in its kΩ mode, displaying the temperature on its Nixie tubes.

![Vintage Nixie multimeter displaying the temperature](thermometer.png)

The 100 kΩ potentiometer provides approximately 1 kΩ steps across a range of roughly 15–115 °F, covering most common temperatures here in Austin. The temperature updates once per minute, and the firmware periodically rolls the digits during configured overnight hours to help reduce uneven cathode wear.

![Detail of the Nixie multimeter thermometer](detail.png)
