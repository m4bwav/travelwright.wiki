`tw.py` lives at `skills/travelwright/scripts/tw.py`. Standard-library Python 3.9+; it prints JSON. The examples below ran against the made-up trip in `skills/travelwright/evals/fixtures` (a weekend in Denver, two sample people).

## extract

Pulls flights, stays, rental cars and rides out of saved email JSON: Gmail connector output, raw Gmail API messages, or a list of `{subject, from, date, body}`.

```sh
python skills/travelwright/scripts/tw.py extract skills/travelwright/evals/fixtures/emails.json --people skills/travelwright/evals/fixtures/people -o out/trip.json
```

```text
{"wrote": "out/trip.json", "items": 4, "skipped": 1, "trip": {"start": "2026-04-10", "end": "2026-04-12"}}
```

`skipped` counts emails that held no booking (a promotion, for example). Every item starts as unverified; the agent sets `verified: true` only for fields it checked against the email. Fields: [trip-schema.md](https://github.com/m4bwav/travelwright/blob/main/skills/travelwright/references/trip-schema.md).

Since 0.4.0 it also reads layouts seen in real mail: airline legs stacked one value per line (code, city, time, then the flight number), hotel mails that advertise a rental car (still read as a stay), stay dates written as a range, addresses split over several lines, and 11-digit phone numbers. Example input: `skills/travelwright/evals/fixtures/emails-stacked.json`.

## events

Lists birthdays (from the people pages) and US holidays that fall inside the trip. `--people` is optional since 0.5.1; without it only holidays are listed. A birthday on 29 February shows on the 28th in a common year.

```sh
python skills/travelwright/scripts/tw.py events out/trip.json --people skills/travelwright/evals/fixtures/people
```

```text
[
  {
    "date": "2026-04-11",
    "event": "Alex Sample's birthday (turns 8)",
    "kind": "birthday"
  }
]
```

## render

Writes the checklist as markdown. The output folder is created if missing (since 0.1.3).

```sh
python skills/travelwright/scripts/tw.py render out/trip.json --people skills/travelwright/evals/fixtures/people -o out/packing-plan.md
```

```text
{"wrote": "out/packing-plan.md"}
```

The checklist has sections for dates inside the trip, logistics from email, today, carry-on, clothes, each person and local facts. It flags amphetamine medicines to Japan as "do not carry" and names the UAE permit route (since 0.1.2).

A trip by car gets road-trip lines and an "In the car" section instead of the flight lines (since 0.5.0).

## stops

Compares overnight stops on a long drive from a plan file.

```sh
python skills/travelwright/scripts/tw.py stops skills/travelwright/evals/fixtures/stops.json --md
```

`--md` prints a table; without it you get JSON. `-o FILE` writes to a file. The output and what the columns mean are on [Overnight stops](Overnight-Stops).
