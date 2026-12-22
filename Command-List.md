<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `tw.py` 0.5.2, printed from the tool's own help.

| command | what it does |
|---|---|
| [`extract`](#extract) | flights, hotels, cars, rides from saved emails |
| [`events`](#events) | birthdays and US holidays inside the trip dates |
| [`render`](#render) | the trip as a dated checklist |
| [`stops`](#stops) | compare overnight stops on a multi-day drive |

## extract

Flights, hotels, cars, rides from saved emails

<details><summary>Usage and options</summary>

```text
usage: tw.py extract [-h] [-o OUT] [--people PEOPLE] emails [emails ...]

positional arguments:
  emails

options:
  -h, --help       show this help message and exit
  -o, --out OUT
  --people PEOPLE  FamilyTree people folder: adds events to trip.json
```

</details>

## events

Birthdays and US holidays inside the trip dates

<details><summary>Usage and options</summary>

```text
usage: tw.py events [-h] [--people PEOPLE] trip

positional arguments:
  trip

options:
  -h, --help       show this help message and exit
  --people PEOPLE  FamilyTree people folder: adds birthdays
```

</details>

## render

The trip as a dated checklist

<details><summary>Usage and options</summary>

```text
usage: tw.py render [-h] [--people PEOPLE] [-o OUT] [--today TODAY] trip

positional arguments:
  trip

options:
  -h, --help       show this help message and exit
  --people PEOPLE
  -o, --out OUT
  --today TODAY
```

</details>

## stops

Compare overnight stops on a multi-day drive

<details><summary>Usage and options</summary>

```text
usage: tw.py stops [-h] [--md] [-o OUT] plan

positional arguments:
  plan

options:
  -h, --help     show this help message and exit
  --md
  -o, --out OUT
```

</details>
