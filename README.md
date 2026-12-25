# 🚲 Bike-lane road quality sensor

A handlebar-mounted ESP32 logger that measures how rough a bike lane really is. It logs vibration (IMU) and position (GPS) to an SD card every second, scores ride comfort with an ISO 2631-based method, and draws a map that flags the roughest segments.

🌐 **Live ride report:** https://felis11011.github.io/fwlis-bike-/

![sensor on the handlebar](sensor-on-handlebar.jpg)

## How it works
```
MPU6050 IMU ─┐
             ├─► ESP32 ─► SD card (CSV) ─► map_ride.py ─► comfort map + report
GPS module ──┘
```
- **Calibration:** the IMU is zeroed at start; offsets are written into the CSV header.
- **Comfort score:** RMS acceleration per segment mapped to a 0–100 score (ISO 2631-based), with sharp spikes counted as bumps.
- **Map:** each point coloured green → dark red by comfort, with speed, bumps and RMS in the popup.

## Files
| File | What it is |
|---|---|
| `final-code.ino` | ESP32 firmware: IMU + GPS + SD logging, status LED |
| `map_ride.py` | turns a ride CSV into an interactive comfort map (pandas + folium) |
| `sample-ride.csv` | example ride log (GPS trimmed near the start and end for privacy) |
| `index.html` | the live ride report (GitHub Pages) |

## Run it
**Hardware:** ESP32 dev board · MPU6050 (SDA 21, SCL 22) · GPS module (RX 16, TX 17, 9600 baud) · micro-SD module (CS 5, SCK 18, MOSI 23, MISO 19).

**Firmware:** Arduino IDE with the `MPU6050` and `TinyGPSPlus` libraries → upload `final-code.ino`.

**Map:**
```bash
pip install pandas folium
python3 map_ride.py     # reads ride.csv (with comfort, rms, bumps columns), writes ride_map.html
```

## License
MIT
