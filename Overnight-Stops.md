For a drive too long for one day, travelwright finds places to sleep on the way and compares them. Your agent reads each hotel's own site and the drive times on Google Maps. `tw.py stops` does the clock arithmetic and rules out stops that cannot work. It never books.

Ask for it in plain words: "where should we stop overnight on the drive to Nashville, somewhere with a pool for the kids".

## The table

The example is made up and ships with the plugin.

```sh
python skills/travelwright/scripts/tw.py stops skills/travelwright/evals/fixtures/stops.json --md
```

```text
Leave Fri Mar 19, 8:00 AM, arrive by Sat Mar 20, 5:30 PM. Breaks: 15 min per 2 hours of driving. Direct drive: 16 h 20 min.

| Stop | Day 1 | Arrive | Leave by | Day 2 | Extra | Cost | Pool | Check |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Pinecrest Suites, Kansas City, MO | 8 h 40 min | Fri Mar 19, 6:40 PM | Sat Mar 20, 8:30 AM | 8 h 00 min | +20 min | $247 with taxes and fees | indoor | nothing open |
...

Ruled out:

- Lakeshore Resort: outdoor pool only and expected high 52 F: not a pool stop in that weather, heated or not
```

"Leave by" is worked back from the time you have to arrive, in the destination's time zone. "Extra" is the time added to the direct drive.

## What it rules out

- A stop that misses the deadline.
- With a pool wanted: an outdoor-only pool below 75 F, or from November to March when no temperature is given. Say that an outdoor pool is fine, and it counts.
- A pool that is closed that night or does not let children in.

Everything still unread is listed: a missing drive time comes with the Google Maps link to open.

## Prices

The table shows the hotel's own total with taxes and fees. In the US a hotel must show a price that already holds every mandatory fee, such as a resort fee ([16 CFR part 464](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-D/part-464)). Taxes may come on top.

The plan file and all its fields are in [road-trip.md](https://github.com/m4bwav/travelwright/blob/main/skills/travelwright/references/road-trip.md).
