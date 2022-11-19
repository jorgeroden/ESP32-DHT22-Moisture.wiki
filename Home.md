Welcome to the ESP32-DHT22-Moisture wiki!
# Description

Simulation of an irrigation control system for a plant. Monitoring of temperature (Celsius), air humidity and soil moisture with ESP32.

#Materials:

Board ESP 32 WEMOS LOLIN 32
Protoboard
* 1 x LED
* 1 x DHT 22
* 1 x SOIL MOISTURE SENSOR

When the soil (moisture sensor) is "dry" a LED lights up that simulates the activation of a solenoid valve to start irrigation. When the soil is wet, the LED remains off (no watering).
The data is sent every 15 seconds to the Thingspeak platform for monitoring.
 URL: [https://thingspeak.com/channels/1941900](https://thingspeak.com/channels/1941900)

# Program

https://github.com/jorgeroden/ESP32-DHT22-Moisture/blob/main/irrigation_system.ino

# Wiring diagram and connection table

ESP32 -> components
--------------------
* D0    -> LED
* D32   -> DHT data pin
* D34   -> Analog output soil moisture sensor

![esquema1](https://user-images.githubusercontent.com/7198454/202787484-e922b0ef-0b00-4bd2-8fa7-e304d6114578.png)
(https://wokwi.com/projects/new/esp32)

# Working prototype video.

[https://www.youtube.com/watch?v=I_y63VFGErQ](https://www.youtube.com/watch?v=I_y63VFGErQ)







