# EarthQuake

An Android app that shows a list of earthquakes with their magnitude, location and time, using data in the format of the [USGS Earthquake API](https://earthquake.usgs.gov/fdsnws/event/1/).

![Android](https://img.shields.io/badge/platform-Android-3DDC84)
![Java](https://img.shields.io/badge/language-Java-orange)
![minSdk](https://img.shields.io/badge/minSdk-22-blue)

## What it does

The app opens on a scrolling list. Each row shows one earthquake:

| Field | Source in the GeoJSON |
|---|---|
| Magnitude | `properties.mag` |
| Location | `properties.place`, for example "88km N of Yelizovo, Russia" |
| Time | `properties.time` (milliseconds since 1970) |

> **Note:** the app does not call the live API yet. `QueryUtils` parses a **built-in sample response** containing 10 earthquakes of magnitude 6 or more from January 2016. That sample is what the USGS query `format=geojson&starttime=2016-01-01&endtime=2016-01-31&minmag=6&limit=10` returned. See [Next steps](#next-steps).

## How it works

```
app/src/main/java/com/example/earthquake/
├── MainActivity.java       # Loads the list and attaches the adapter to the ListView
├── QueryUtils.java         # Holds the sample USGS GeoJSON and parses it into Earthquake objects
├── Earthquake.java         # Model: magnitude, location, date
└── EarthquakeAdapter.java  # ArrayAdapter that fills each list row
app/src/main/res/layout/
├── activity_main.xml       # ListView
└── eathquake_list_item.xml # Row layout: magnitude, location, date
```

1. `MainActivity` calls `QueryUtils.extractEarthquakes()`.
2. That method reads the `features` array from the JSON. For each item it takes `mag`, `place` and `time` and creates an `Earthquake`.
3. `EarthquakeAdapter` fills one row per earthquake in the `ListView`.

## Requirements

| | Version |
|---|---|
| Compile / target SDK | 30 |
| Minimum SDK | 22 |
| Libraries | AndroidX AppCompat 1.1.0, ConstraintLayout 1.1.3 |

## Getting started

```bash
git clone https://github.com/monk78/EarthQuake.git
```

Open the folder in Android Studio, let Gradle sync, and run the app on an emulator or device.

## Next steps

- **Fetch live data.** Request a URL such as
  `https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson&orderby=time&minmag=5&limit=20`
  on a background thread, for example with a `Loader`, an `ExecutorService` or coroutines. Then parse the response instead of the built-in string. This also needs the `INTERNET` permission in `AndroidManifest.xml`.
- **Format the output.** Show the time as a readable date (it is currently raw milliseconds) and the magnitude to one decimal place. Colour each row by severity.
- **Open details.** Open the event's USGS page (`properties.url`) when a row is tapped.
