# ESI---EXP-10

# EXP 10 – IMPLEMENTATION OF AN IoT-BASED APPLICATION USING RASPBERRY PI

**Name:** SIVACHARAN S
**Register Number:** 212225060267

## AIM
To implement an IoT-based environmental monitoring application using a Raspberry Pi Pico W and MicroPython, reading temperature and humidity from a DHT22 sensor and displaying the values for monitoring.

## HARDWARE / SOFTWARE TOOLS REQUIRED
- Raspberry Pi Pico W
- DHT22 temperature and humidity sensor
- Breadboard
- Jumper wires
- USB cable
- PC/laptop
- Wokwi online simulator
- MicroPython

> The Raspberry Pi Pico W is used because it has built-in Wi-Fi, which IoT applications need.

## CIRCUIT DIAGRAM
<img width="702" height="575" alt="Circuit diagram" src="https://github.com/user-attachments/assets/228c7c34-60fd-447f-bfc0-96128f539c85" />

## CIRCUIT CONNECTIONS
| DHT22 Pin | Raspberry Pi Pico W |
| --------- | ------------------- |
| VCC       | 3.3V                |
| DATA      | GPIO 21             |
| GND       | GND                 |

## IoT APPLICATION FLOW
```text
DHT22 Sensor
      ↓
Raspberry Pi Pico W
      ↓
Read Temperature and Humidity
      ↓
Process Sensor Data
      ↓
Display Sensor Values
```

## PROCEDURE
### Step 1: Create the Wokwi project
1. Open Wokwi and create a new **Raspberry Pi Pico W** project.
2. Select **MicroPython**.
3. Add a DHT22 sensor.

### Step 2: Connect the DHT22
1. VCC → 3.3V
2. GND → GND
3. DATA → GPIO 21

### Step 3: Write the program
1. Import `machine.Pin`, `dht` and `time`.
2. Create a DHT22 object on GPIO 21.
3. In a loop, measure and print temperature and humidity every 3 seconds.

### Step 4: Run the simulation
1. Start the simulation.
2. Observe the temperature and humidity in the serial console.
3. Change the DHT22 values using the Wokwi controls and check that the readings update.

## PROGRAM
```python
from machine import Pin
import dht
import time

time.sleep(0.1)

sensor = dht.DHT22(Pin(21))

while True:
    sensor.measure()
    temperature = sensor.temperature()
    humidity = sensor.humidity()

    print(f"Temperature = {temperature}")
    print(f"Humidity = {humidity}")
    print("----------------------------")

    time.sleep(3)
```

## OUTPUT
<img width="1920" height="1080" alt="Output" src="https://github.com/user-attachments/assets/3be5ebec-3e68-4db8-ba23-3c80a61f7abd" />

## RESULT
The IoT-based environmental monitoring application was implemented using the Raspberry Pi Pico W in Wokwi. The DHT22 sensor was interfaced with the Pico W, and the temperature and humidity readings were acquired and displayed for monitoring.
