# 🌱 Plant Monitor (M5StickC Plus)

A small, solar-powered plant monitor built on the **M5StickC Plus**. It sits next to an indoor plant, wakes up periodically to log soil moisture, light, temperature and humidity, and sleeps the rest of the time. Press a button to see the current stats on the screen; enter **sync mode** to push the logged history over WiFi to a dashboard on your computer.

> Status: planning / early prototype

---

## Goals

- **No cable to the plant.** Powered by a solar panel on the window + the Stick's onboard battery.
- **Passive logging.** Wake on a timer, read sensors, store the reading, back to deep sleep.
- **On-demand display.** Front button wakes the screen and shows current readings and trends.
- **On-demand sync.** WiFi is only turned on when explicitly requested, to save power.
- **Dashboard over time.** Readings are viewed as charts on a computer.
- Should also work for a **moss / terrarium** setup (see notes below).

---

## How it works

```
 ┌──────────────┐  I2C (Grove)   ┌────────────────────┐   WiFi (sync mode only)   ┌──────────────────┐
 │ Light sensor │───────────────▶│                    │──────────────────────────▶│ API on computer  │
 │ Temp/Humidity│───────────────▶│  M5StickC Plus     │   POST batch of readings  │ (FastAPI+SQLite) │
 └──────────────┘                │  - deep sleep      │◀──────────────────────────│                  │
 ┌──────────────┐  Analog (G36)  │  - logs to flash   │   ack + current time      └────────┬─────────┘
 │ Soil moisture│───────────────▶│  - RTC timestamps  │                                    │
 └──────────────┘                └─────────▲──────────┘                           ┌────────▼─────────┐
                                           │ 5V in                                │    Dashboard     │
                              ┌────────────┴───────────┐                          └──────────────────┘
                              │ Solar panel → 5V module│
                              └────────────────────────┘
```

### Device states

| State | Trigger | What happens | WiFi | Screen |
|---|---|---|---|---|
| **Sleep** | default | Deep sleep, RTC timer running | off | off |
| **Log** | timer (every 15–30 min) | Power sensors, read, append to flash, sleep | off | off |
| **View** | front button (A) | Show current readings + trend, timeout ~10 s | off | on |
| **Settings** | button B (short) in View | Cycle screens / change settings | off | on |
| **Sync** | button B (long) | Connect WiFi, upload unsynced readings, get time, sleep | **on** | on (status) |

### Buttons

| Button | Press | Action |
|---|---|---|
| A (front, G37) | short | Wake + show stats / next screen |
| B (side, G39) | short | Cycle settings / values |
| B (side, G39) | long | Enter sync mode |
| Power (side, AXP192) | short | Back / cancel |
| Power (side, AXP192) | long (~6 s) | Hardware power off (built-in, can't be changed) |

---

## Hardware

### Bill of materials (draft)

| # | Part | Purpose | Qty | Notes | Status |
|---|---|---|---|---|---|
| 1 | M5StickC Plus | MCU, screen, buttons, RTC, 120 mAh battery | 1 | Owned | ✅ |
| 2 | Capacitive soil moisture sensor v1.2 / v2.0 | Soil moisture | 1 | **Not** the resistive two-prong type (corrodes) | ☐ |
| 3 | VEML7700 (or BH1750 / M5 DLight unit) | Light level (lux) | 1 | I2C | ☐ |
| 4 | SHT40 (or M5 ENV III / ENV IV unit) | Air temp + humidity | 1 | I2C; most important sensor for moss/terrarium | ☐ |
| 5 | Grove hub (1-to-3) | Share the I2C Grove port | 1 | Only needed if not daisy-chaining | ☐ |
| 6 | Grove cables / Dupont jumpers | Wiring | – | | ☐ |
| 7 | Solar panel, 6 V, ~5–10 W | Power | 1 | Facing out of a south/west window works best | ☐ |
| 8 | 5 V regulator module (buck/boost, wide input) | Panel → stable 5 V for the Stick | 1 | Never wire the panel directly to the Stick | ☐ |
| 9 | Thin 2-core wire | Window → plant | – | | ☐ |
| 10 | *(optional)* DS18B20 waterproof probe | Soil temperature | 1 | 1-Wire | ☐ |
| 11 | *(optional, later)* 1000–2000 mAh LiPo + solar LiPo charger (CN3065 / CN3791) | Buffer for dark weeks | 1 | Only if the onboard battery isn't enough | ☐ |
| 12 | *(optional)* USB power meter | Measure real sleep/active current | 1 | Very useful early on | ☐ |
| 13 | Enclosure / stake / mount | Hold it at the plant | 1 | 3D print? | ☐ |

### Pin map (draft – verify against the M5StickC Plus docs)

| Stick pin | Connected to | Notes |
|---|---|---|
| Grove G32 (SDA) / G33 (SCL) | VEML7700, SHT40 | I2C. Grove supplies 5 V power with 3.3 V logic; check the breakouts accept 5 V |
| G36 | Soil sensor analog out | ADC1, input only. **Avoid G25/G26 for analog**: they are on ADC2, which doesn't work while WiFi is on |
| G26 | Soil sensor VCC (switched) | Used as a digital output to power the sensor only while reading |
| 5V (header) | 5 V regulator output from the solar panel | Charges the onboard battery via the AXP192. Confirm this pin accepts input |
| GND | Common ground | |

---

## Power budget

Rough estimate, **to be replaced with measured values**:

| Item | Value |
|---|---|
| Onboard battery | 120 mAh |
| Assumed average draw | ~1 mA → **~5 days** on battery alone, no sun |
| Energy needed per day | ~0.1 Wh |
| 5–10 W panel behind a window, grey winter day | maybe ~0.2–1 Wh/day |

⚠️ The 5-day figure assumes ~1 mA average. The Stick's deep-sleep current is higher than a bare ESP32's (power chip and peripherals), so **measure it first**. If the real number is several mA, battery life drops to a day or two and the extra LiPo (BOM #11) moves up the list. Logging battery voltage to the dashboard will show whether solar keeps up.

Power-saving rules:
- WiFi only in sync mode
- Sensors powered only during a reading
- Short screen timeout
- Log interval 15–30 min (30–60 min for a terrarium)

---

## Data

Each reading (stored in LittleFS, ~16–20 bytes):

| Field | Type | Unit |
|---|---|---|
| `ts` | uint32 | Unix time (from onboard RTC, set during sync) |
| `soil` | uint16 | raw ADC + calibrated % |
| `lux` | float | lux |
| `temp` | int16 | °C × 100 |
| `rh` | uint16 | % × 100 |
| `vbat` | uint16 | mV |

At one reading every 15 min, that's ~96/day, so flash will hold months of unsynced data.

### Sync protocol (device pushes)

1. Device connects to WiFi.
2. `POST /api/readings` with a JSON batch of unsynced readings plus a device ID.
3. Server stores them and replies `{ "ok": true, "last_ts": ..., "server_time": ... }`.
4. Device marks those readings as synced (or deletes them) and sets its RTC from `server_time`.
5. Repeat until everything is uploaded, then WiFi off and back to sleep.

Why push instead of hosting an API on the Stick: the device only needs WiFi for a few seconds and doesn't have to stay awake waiting for the dashboard to poll.

---

## Software

- **Firmware:** PlatformIO + Arduino framework, `M5Unified` (or `M5StickCPlus`) library
- **Server:** Python, FastAPI + SQLite
- **Dashboard:** simple web page with charts served by the API (or InfluxDB + Grafana as an alternative)

### Proposed repo layout

```
plant-monitor/
├── README.md
├── firmware/            # PlatformIO project
│   ├── platformio.ini
│   └── src/
│       ├── main.cpp
│       ├── sensors.*    # read soil / light / env
│       ├── storage.*    # LittleFS ring buffer
│       ├── display.*    # screens
│       └── sync.*       # WiFi + upload
├── server/              # FastAPI + SQLite
│   ├── app.py
│   └── requirements.txt
├── dashboard/           # static HTML/JS charts
├── hardware/
│   ├── bom.md
│   └── wiring.md / photos
└── docs/
    └── calibration.md   # soil sensor dry/wet values
```

---

## Roadmap

- [ ] **0. Measure:** flash a deep-sleep sketch and measure sleep + active current
- [ ] **1. Sensors on the bench:** read soil, light, temp/humidity over USB serial
- [ ] **2. Calibrate soil sensor:** record values in dry air and in water / saturated soil
- [ ] **3. Sleep/log loop:** timer wake, read, write to LittleFS, sleep
- [ ] **4. View mode:** button wake, show stats, screen timeout
- [ ] **5. Server:** FastAPI endpoint + SQLite
- [ ] **6. Sync mode:** upload batch, ack, RTC time sync
- [ ] **7. Dashboard:** charts over time
- [ ] **8. Solar:** panel + regulator, log battery voltage, watch for a few weeks
- [ ] **9. Enclosure** and final placement
- [ ] **10. (If needed)** add a LiPo buffer battery

---

## Moss / terrarium notes

- Keep the **Stick outside** the enclosure and run only the sensor leads inside. Condensation will damage the electronics.
- For moss, **air humidity matters more than soil moisture**. Moss sits on the surface, and capacitive probes need a few cm of substrate to read reliably.
- Put the light sensor **at moss level**, and add a **temperature alarm**: direct sun can overheat a closed jar quickly.
- Readings change slowly, so a 30–60 min log interval is fine.

---

## Open questions

- [ ] Actual deep-sleep current of the Stick?
- [ ] Which window does the panel go in (direction)?
- [ ] Is the onboard 120 mAh enough through December/January?
- [ ] Alert thresholds per plant (e.g. "water me" moisture level)?
- [ ] Show alerts on the Stick's screen, the dashboard, or both?
