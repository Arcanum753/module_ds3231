# module_ds3231

Опциональный модуль RTC DS3231 (I2C) для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core): время, будильники, выход SQW/INT#, автокоррекция при старте и источник времени для `core_sys`.
/ Optional DS3231 real-time clock (I2C) module for EspModular-Core: timekeeping, alarms, SQW/INT# output, startup auto-correction and a `core_sys` time source.

## Features

- DS3231 on the shared `Wire` bus: address `0x68` (auto-detected, `addr: 0` in config).
- Registers a read/write `core_sys` time source `ds3231` (priority 50): reads RTC time in one I2C transaction and writes system time back to the RTC.
- Startup auto-correction (`autoCorrectOnStart`, default `true`): if the RTC is invalid or has the OSF bit set, the module writes the system/fallback time and waits for a valid source event to correct it once.
- Alarm 1 and Alarm 2 configuration, temperature readout, OSF/status diagnostics.
- SQW/INT# monitoring and SQW mode/control bits on ESP32 (`DS3231_SQW_PIN`, default GPIO13); polling or GPIO interrupt.
- Default pins: I2C — ESP32 SDA=21/SCL=22, ESP8266 SDA=4/SCL=5.
- Platforms: ESP8266 and ESP32 (SQW GPIO — ESP32 only).
- Environment examples: `esp32-ds3231`, `esp8266-ds3231`.

## Resources (`core_state`)

Does not publish `core_state` resources.

Registers the `core_sys` time source **`ds3231`** (priority `50`, read/write) with status `not connected` / `osf (battery low?)`.

## Configuration

`/config_ds3231.json`:

| Field | Description |
|---|---|
| `addr` | I2C address; `0` = auto-detect (`0x68` default) |
| `autoPoll` | Periodic RTC polling |
| `autoCorrectOnStart` | Correct an invalid/OSF RTC at startup (default `true`) |
| `pollInterval` | Poll interval, seconds |
| `sqwEnabled` | Enable SQW/INT# GPIO monitoring (ESP32) |
| `sqwMode` | `0` = polling via EERTOS timer, `1` = interrupt |
| `sqwLevelActive` | Active level: `false` = LOW, `true` = HIGH |
| `ctrlBbsqw` | Control register: `BBSQW` (square wave output) |
| `ctrlRs` | Control register: `RS[1:0]` square-wave frequency |
| `ctrlIntcn` | Control register: `INTCN` (alarm interrupt vs square wave) |
| `ctrlA1ie` | Control register: Alarm 1 interrupt enable |
| `ctrlA2ie` | Control register: Alarm 2 interrupt enable |

Saving is performed only by the web Save or `ds3231 save`; setters apply changes in RAM.

## Web & Terminal

Web page: `ds3231.html` (`web/_menu.html`).

HTTP endpoints:

- `GET /ds3231/info` — CVT status and settings;
- `GET /ds3231/read` — live RTC time/status;
- `GET /ds3231/poll` — poll RTC;
- `POST /ds3231/set_time` — set RTC time;
- `POST /ds3231/set_alarm1`, `POST /ds3231/set_alarm2` — configure alarms;
- `POST /ds3231/set_reg` — write RTC/control registers;
- `POST /ds3231/save` — save configuration;
- `GET /ds3231/ver` — module version.

Terminal command `ds3231` (`ds3231 help`):

- `show`, `time`, `set <epoch|YYYY-MM-DD HH:MM:SS>`, `temp`;
- `alarm1 [<hh:mm:ss> <mode 0..4> <n> [dow]]`, `alarm2 [<hh:mm> <mode 0..3> <n> [dow]]`, `alarms`;
- `sqw [on|off|poll|int]`, `sqr [intcn|bbsqw [<0..3>]|rs <0..3>]`;
- `autocor on|off`, `save`, `help`.

Hidden aliases: `ds-alarm`, `ds-sqw`, `ds-sqr`.

## Installation

1. Clone this repository into `src/module_ds3231` (or run `python python/fetch_modules.py --env esp32-ds3231`).
2. Add `+<module_ds3231/>` to the target env `src_filter`.
3. Add `src/module_ds3231/module_ds3231.ini` to `extra_configs` in `platformio.ini`.
4. Build the env; the module is registered via `[registry]`.

```bash
pio run -e esp32-ds3231
pio run -e esp8266-ds3231
```

See [`AGENTS.md`](AGENTS.md) for architecture, time-source rules and terminal details.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
