<p align="center">
  <a href="https://bahnatlas.org"><img src="images/logo.png" width="96" alt="Bahn-Atlas logo"></a>
</p>

<h1 align="center">Bahn-Atlas</h1>

<p align="center">
  Live trains, trams and buses in Germany on one map, and a journey planner that helps when your train is late.<br>
  <b><a href="https://bahnatlas.org">Open bahnatlas.org</a></b>
</p>

[![Live map of Berlin with trains, trams and buses and their delays](images/live-map.jpg)](https://bahnatlas.org)

> [!NOTE]
> This page is only about the project. The source code is private.

## What you can do with it

- **Watch the live map.** Trains, S-Bahn, U-Bahn, trams, buses and ferries move along their real tracks and roads, with their delays.
- **Plan a journey** between about 250,000 stations and stops, or to any address, shop or sight in Germany. You can search for Deutschlandticket journeys only.
- **Know if you will make your change.** Atlas Pilot estimates the chance of catching each connection and finds another way when it looks bad.
- **See departures and arrivals** for stations and stops.
- **Follow trains abroad** on the map in Switzerland, the Netherlands, Belgium and France.

It is free and needs no account, and it does not use cookies or tracking. It works in the browser on phones and computers, in English, German, French, Italian and Dutch.

<p align="center"><img src="images/phone.jpg" width="300" alt="Bahn-Atlas on a phone"></p>

## How it works

Bahn-Atlas combines the public timetable with live delay data, and works out where each vehicle should be right now. Positions on the map are therefore estimates, not GPS. The chances of making a change come from how late each train usually is and how late it is today.

Built with Python (FastAPI, DuckDB), JavaScript and MapLibre.

## Questions

**Is it open source?** No. The code is private, all rights reserved.

**Is it an official Deutsche Bahn site?** No. It is a private, non-commercial student project and not connected to Deutsche Bahn.

**I found a mistake or have an idea.** Please use the [feedback form](https://bahnatlas.org/feedback) or open an issue here.

## Link to Bahn-Atlas

You are welcome to mention it in your README or on your website:

```markdown
[Bahn-Atlas](https://bahnatlas.org): live trains and journeys in Germany
```

## Data sources

Timetables: DELFI e.V. via [GTFS.de](https://gtfs.de/) (CC BY 4.0). Live data: GTFS.de (CC BY-SA 4.0). Map data: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL), tiles by [OpenFreeMap](https://openfreemap.org/) © [OpenMapTiles](https://www.openmaptiles.org/). [All sources](https://bahnatlas.org/impressum#quellen).

---

**Aditya Ghatage · Ayesha Siddikha · Kush Vankawala**

© 2026 Aditya Ghatage. All rights reserved. [Legal notice](https://bahnatlas.org/impressum) · [Privacy](https://bahnatlas.org/datenschutz)
