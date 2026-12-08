<p align="center">
  <a href="https://bahnatlas.org"><img src="images/logo.png" width="112" alt="Bahn-Atlas logo"></a>
</p>

<h1 align="center">Bahn-Atlas</h1>

<p align="center">
  <b>Germany's trains, trams and buses, live in 3D. And a Plan B when yours is late.</b>
</p>

<p align="center">
  <a href="https://bahnatlas.org"><img src="https://img.shields.io/badge/open-bahnatlas.org-e2001a?style=for-the-badge" alt="Open bahnatlas.org"></a>
  <img src="https://img.shields.io/badge/price-free-2ea44f?style=for-the-badge" alt="Free">
  <img src="https://img.shields.io/badge/cookies-none-1a73e8?style=for-the-badge" alt="No cookies">
  <img src="https://img.shields.io/badge/languages-5-8250df?style=for-the-badge" alt="5 languages">
</p>

[![Live map of Berlin: trains, trams and buses with their delays](images/live-map.jpg)](https://bahnatlas.org)

Your train is 12 minutes late and your change takes 8. Will you make it? If not, what now?

Most apps tell you after you have missed it. Bahn-Atlas estimates your chance **while you are still on the train**, and looks for another way: get off one stop earlier, take the U-Bahn, or wait for the next train.

## In numbers

| | |
| ---: | :--- |
| **252,000** | stations and stops you can travel between |
| **47 million** | stop-to-stop rides in the timetable behind the search |
| **20 million** | addresses, plus 3.3 million places and streets, in our own search index |
| **6,000+** | vehicles moving on the map on a weekday evening |
| **5 countries** | on the live map: Germany, Switzerland, the Netherlands, Belgium and France |
| **0** | accounts, cookies or trackers |

## What it does

### 🗺️ A live map you can fly through
Trains, S-Bahn, U-Bahn, trams, buses and ferries drive as small 3D models along their real tracks and roads. Delays show in red. Tap any vehicle for its route and all its stops.

### 🧭 Journeys from door to door
Type a station, an address, a shop or a sight. The planner combines trains, local transport and walking, and can search for **Deutschlandticket** journeys only.

### 🛟 Atlas Pilot: your Plan B
For every change, Atlas Pilot estimates your chance of making it and finds the best other way if it looks bad. It can alert your phone when something goes wrong, even while the site is closed, and tells you about your passenger rights when you arrive late.

### 🚉 Departures and timetables
See what leaves next from stations and stops, or type a line such as "RE 1" or "Bus 42" to see when it comes.

<p align="center">
  <img src="images/phone.jpg" width="320" alt="Bahn-Atlas on a phone, light mode">
  &nbsp;&nbsp;
  <img src="images/phone-dark.jpg" width="320" alt="Bahn-Atlas on a phone, dark mode">
</p>

<p align="center"><sub>Made for phones first. Light and dark, in English, German, French, Italian and Dutch.</sub></p>

## How it works

```mermaid
flowchart LR
    A["Timetable<br>all of Germany"] --> E(("Bahn-Atlas"))
    B["Live delays<br>checked every 10 s"] --> E
    C["Past delays<br>of each train"] --> E
    D["OpenStreetMap<br>tracks, roads, places"] --> E
    E --> F["Live 3D map"]
    E --> G["Journey planner"]
    E --> H["Atlas Pilot"]
```

**Where is the train?** The public live feed has no GPS positions. Bahn-Atlas works out each position from the timetable, the current delay and the real shape of the track. Positions are therefore good estimates, not exact.

**Will I make my change?** Each train has its own history: how late it usually is at this station, at this hour. Bahn-Atlas combines that with its delay right now and gives an honest percentage.

**Are the percentages any good?** They were tested on 2.46 million recorded cases from October 2026. What was given a 95 % chance happened 97 % of the time; what was given 85 % happened 80 % of the time.

**Why is there no tracking?** Because a map does not need to know who you are. Saved trips and settings stay in your browser.

## The hard parts

- **Planning across every mode.** One search can go from a village bus to an ICE to a tram, through a timetable of 47 million rides.
- **Trains on their own tracks.** Vehicles follow railway lines and streets from OpenStreetMap instead of straight lines between stops.
- **A new timetable about every week.** The server checks for one each morning, tests it, and goes back by itself if something is wrong.
- **All on one small server.** The whole site runs on 2 processor cores and 12 GB of memory.

**Built with** Python, FastAPI, DuckDB, SQLite, plain JavaScript, WebGL and MapLibre.

## The story

Bahn-Atlas began on 28 November 2026 at the Codex Community Hackathon, and went online at [bahnatlas.org](https://bahnatlas.org) within days. It has been growing ever since, mostly from the feedback of people who use it.

## Questions

<details>
<summary><b>Can I see the code?</b></summary>
<br>
No. This page is only about the project; the source code is private, all rights reserved.
</details>

<details>
<summary><b>Is it an official Deutsche Bahn site?</b></summary>
<br>
No. It is a private, non-commercial student project and not connected to Deutsche Bahn.
</details>

<details>
<summary><b>Do I have to install anything?</b></summary>
<br>
No, it runs in your browser. If you like, add it to your home screen and it opens like an app.
</details>

<details>
<summary><b>I found a mistake or have an idea. Where can I tell you?</b></summary>
<br>
Please use the <a href="https://bahnatlas.org/feedback">feedback form</a> or open an issue here.
</details>

## Like it?

Give this page a ⭐ and tell someone who takes the train. To mention Bahn-Atlas in your README or on your website:

```markdown
[Bahn-Atlas](https://bahnatlas.org): live trains and journeys in Germany
```

## Data sources

Timetables: DELFI e.V. via [GTFS.de](https://gtfs.de/) (CC BY 4.0). Live data: GTFS.de (CC BY-SA 4.0). Past delays: Deutsche Bahn (CC BY 4.0). Map data: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL), tiles by [OpenFreeMap](https://openfreemap.org/) © [OpenMapTiles](https://www.openmaptiles.org/). [All sources](https://bahnatlas.org/impressum#quellen).

---

<p align="center">
  <b>Aditya Ghatage · Ayesha Siddikha · Kush Vankawala</b>
</p>

<p align="center">
  © 2026 Aditya Ghatage. All rights reserved. <a href="https://bahnatlas.org/impressum">Legal notice</a> · <a href="https://bahnatlas.org/datenschutz">Privacy</a>
</p>
