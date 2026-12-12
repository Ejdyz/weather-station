# ESPHome weather station

`weather_station.yaml` replaces the Arduino firmware for the existing classic ESP32 wiring. It publishes the station readings and the derived values used by the website to Home Assistant. The light sensor and DS1302 RTC are intentionally omitted: HA supplies time, while the website can keep its existing sunrise, sunset, moon, and historical calculations.

## Before flashing

The config assumes:

- A classic ESP32 DevKit (`esp32dev`), with the BMP280 on the default I2C pins GPIO21/22.
- SHT40 on GPIO32/27, address `0x44`.
- BMP280 at address `0x77` (the address used by the current firmware by default; change to `0x76` if the I2C scan finds that instead).
- Anemometer contact on GPIO13, rain gauge contact on GPIO14, and the analog wind vane on GPIO35.
- The existing vane calibration table and sensor scale factors remain valid: `0.34 m/s per Hz` and `0.2794 mm per rain tip`.
- The station is still at 400 m elevation for the sea-level pressure calculation.

Check that your contacts are safe for 3.3 V GPIO before connecting them. The firmware's vane ADC table is preserved as raw 12-bit readings; if the wind direction appears wrong after flashing, inspect `Wind Vane ADC Raw` in HA and recalibrate the eight readings in the `on_value` lambda.

## Secrets and installation

Place `weather_station.yaml` and a `secrets.yaml` alongside each other in the directory mounted into your ESPHome Docker dashboard. If that directory is this repository's `Hardware/` folder, create `Hardware/secrets.yaml` (it is git-ignored); if you copy the config elsewhere, put the secrets file alongside that copy instead.

```yaml
wifi_ssid: "your-wifi-name"
wifi_password: "your-wifi-password"
weather_station_api_encryption_key: "replace-with-a-valid-32-byte-base64-key"
weather_station_ota_password: "choose-a-strong-ota-password"
weather_station_fallback_password: "choose-another-strong-password"
```

Generate the API key with `openssl rand -base64 32`. Add `weather_station.yaml` to your ESPHome Docker dashboard's config directory, adjust the board and pins if your hardware differs, then validate, install over USB once, and use OTA for later updates. After it connects, accept the discovered ESPHome device in Home Assistant.

## Keep the public website's current API and database

No website or database changes are needed. Instead, configure a Home Assistant `rest_command` and a one-minute automation that POSTs to the existing `/api/weather` endpoint. Use the website's HTTPS URL, store the URL and API key in Home Assistant's `secrets.yaml`, and send these fields in the JSON body:

- `wind_speed_m_s`: HA Wind Speed entity (m/s)
- `wind_direction`: HA Wind Direction entity (degrees)
- `rain_mm`: HA Rain Last Minute entity (mm accumulated during that minute)
- `temperature_dht`: HA Outside Temperature entity
- `humidity_dht`: HA Outside Humidity entity
- `pressure_hpa`: HA Station Pressure entity (hPa)
- `temperature_bmp`: HA BMP280 Temperature entity
- `sunlight_raw`: JSON `null` (the sensor is intentionally removed)
- `rtc_timestamp`: current UTC time formatted as `YYYY-MM-DDTHH:MM:SSZ`
- `rtc_sync_lost`: JSON `false` (time comes from HA)
- `api_key`: the existing website API key

The website's `StatusApiSchema` requires all of those keys, including the nullable `sunlight_raw`. Use JSON `null`, not the string `"null"`. Make sure the HA automation uses the actual entity IDs created by your ESPHome integration. Keep `api_key` in the HTTPS request body expected by the current endpoint; do not expose a Home Assistant token to the public website or browser.

The website continues to store its existing history and calculate its five-minute aggregates and daily/astronomy data. HA's recorder has its own retention settings; it does not replace the website database archive.

To also expose the website's five-minute maximum wind speed in HA, create a Statistics helper using the Wind Speed entity, `value_max` as the state characteristic, and a five-minute max age. The website continues to calculate its own maximum from the archived minute readings.

For example, merge this into Home Assistant's configuration (do not replace existing `rest_command` or `automation` sections). Add `weather_station_ingest_url` and `weather_station_api_key` to HA's `secrets.yaml`:

```yaml
rest_command:
  weather_station_status:
    url: !secret weather_station_ingest_url
    method: POST
    content_type: application/json
    payload: >-
      {"wind_speed_m_s": {{ wind_speed_m_s | float(default=none) | to_json }},
       "wind_direction": {{ wind_direction | float(default=none) | to_json }},
       "rain_mm": {{ rain_mm | float(default=none) | to_json }},
       "temperature_dht": {{ temperature_dht | float(default=none) | to_json }},
       "humidity_dht": {{ humidity_dht | float(default=none) | to_json }},
       "pressure_hpa": {{ pressure_hpa | float(default=none) | to_json }},
       "temperature_bmp": {{ temperature_bmp | float(default=none) | to_json }},
       "sunlight_raw": null,
       "rtc_timestamp": {{ rtc_timestamp | to_json }},
       "rtc_sync_lost": false,
       "api_key": {{ api_key | to_json }}}

automation:
  - alias: Send weather station data to website
    triggers:
      - trigger: time_pattern
        minutes: "/1"
    actions:
      - action: rest_command.weather_station_status
        data:
          wind_speed_m_s: "{{ states('sensor.wind_speed') }}"
          wind_direction: "{{ states('sensor.wind_direction') }}"
          rain_mm: "{{ states('sensor.rain_last_minute') }}"
          temperature_dht: "{{ states('sensor.outside_temperature') }}"
          humidity_dht: "{{ states('sensor.outside_humidity') }}"
          pressure_hpa: "{{ states('sensor.station_pressure') }}"
          temperature_bmp: "{{ states('sensor.bmp280_temperature') }}"
          rtc_timestamp: "{{ utcnow().strftime('%Y-%m-%dT%H:%M:%SZ') }}"
          api_key: !secret weather_station_api_key
```

Replace the example entity IDs with those HA assigned to the ESPHome entities. The API key remains on the HA server and is sent only to your website over HTTPS.
