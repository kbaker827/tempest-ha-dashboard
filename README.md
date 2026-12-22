# Tempest Weather Station Dashboard for Home Assistant

[![Buy Me a Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/goofoo)

A clean Home Assistant Lovelace dashboard for the [WeatherFlow Tempest](https://weatherflow.com/tempest-weather-system/) weather station.

![Home Assistant](https://img.shields.io/badge/Home%20Assistant-compatible-blue?logo=home-assistant)

## Features

- Current conditions: temperature, feels like, dew point, humidity, pressure, wet bulb
- Wind: speed, gust, lull, average speed, direction, average direction
- Precipitation: type, rain rate, accumulation
- Solar & UV: solar radiation, UV index, illuminance
- Lightning: count and average distance
- Air density
- 24-hour history graphs for all major sensors
- Station battery voltage

## Requirements

- Home Assistant with the [WeatherFlow Tempest integration](https://www.home-assistant.io/integrations/weatherflow_cloud/) installed
- A WeatherFlow Tempest weather station

## Installation

### Step 1 — Find your station ID

Your entity IDs follow the pattern `sensor.st_XXXXXXXX_*`. To find your station ID:

1. In Home Assistant, go to **Developer Tools → States** (the `</>` icon in the sidebar)
2. In the **Filter entities** box, type `st_`
3. Note the 8-digit number in your Tempest entity IDs (e.g. `st_00186377`)

### Step 2 — Download the dashboard

Download [`tempest_dashboard.yaml`](./tempest_dashboard.yaml) and open it in a text editor.

### Step 3 — Replace the station ID

Do a find-and-replace in the file:

- Find: `st_00186377`
- Replace with: your station ID (e.g. `st_00012345`)

### Step 4 — Add to Home Assistant

**Option A — Raw editor (easiest):**

1. Go to **Settings → Dashboards → Add Dashboard** (top right `+`)
2. Give it a name (e.g. `Tempest`) and enable **Show in sidebar**
3. Open the new dashboard
4. Click the pencil icon → **Raw configuration editor**
5. Select all, delete, and paste the contents of your edited `tempest_dashboard.yaml`
6. Click **Save**

**Option B — File-based (yaml mode):**

1. Copy `tempest_dashboard.yaml` to your HA config directory (e.g. `/config/`)
2. Add the following to your `configuration.yaml`:

```yaml
lovelace:
  dashboards:
    tempest-weather:
      mode: yaml
      title: Tempest Weather
      icon: mdi:weather-partly-cloudy
      show_in_sidebar: true
      filename: tempest_dashboard.yaml
```

3. Restart Home Assistant

## Sensors Used

| Sensor | Entity suffix |
|---|---|
| Air Temperature | `_air_temperature` |
| Feels Like | `_feels_like` |
| Dew Point | `_dew_point` |
| Relative Humidity | `_relative_humidity` |
| Station Pressure | `_station_pressure` |
| Wet Bulb Temperature | `_wet_bulb_temperature` |
| Wind Speed | `_wind_speed` |
| Wind Gust | `_wind_gust` |
| Wind Lull | `_wind_lull` |
| Wind Speed Average | `_wind_speed_average` |
| Wind Direction | `_wind_direction` |
| Wind Direction Average | `_wind_direction_average` |
| Precipitation Type | `_precipitation_type` |
| Precipitation Intensity | `_precipitation_intensity` |
| Precipitation | `_precipitation` |
| Solar Radiation | `_solar_radiation` |
| UV Index | `_uv_index` |
| Illuminance | `_illuminance` |
| Lightning Count | `_lightning_count` |
| Lightning Avg Distance | `_lightning_average_distance` |
| Air Density | `_air_density` |
| Battery Voltage | `_battery_voltage` |

## License

MIT
