# Wireless Weather Station

Temperature and humidity telemetry payload built for an amateur rocketry competition, written for the CUOL Rocket Society.

The station reads a DHT11 sensor over GPIO, logs each reading to CSV and plots temperature and humidity live with matplotlib.

## Hardware

- Raspberry Pi
- DHT11 temperature and humidity sensor, data line on GPIO 4

## Files

- `script.py` — main loop: reads the sensor, appends to CSV, updates the live plot. Uses the legacy `Adafruit_DHT` library.
- `dht11.py` — alternative reader using the CircuitPython `adafruit_dht` and `board` libraries.

## Running

```bash
pip install Adafruit_DHT matplotlib
python script.py
```

For the CircuitPython version, install `adafruit-circuitpython-dht` and `Adafruit-Blinka` instead.
