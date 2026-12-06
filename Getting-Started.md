New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. The plugin, as in [Install](#install) below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

In Claude Code:

```sh
/plugin marketplace add m4bwav/travelwright
/plugin install travelwright@travelwright
```

As a plain skill for Copilot, Codex, Cursor or another agent that reads Agent Skills: clone the repository and link `skills/travelwright` into the agent's skills folder. Not tested on those agents.

## What it needs

- Read access to your mail (in Claude, the Gmail connector). This is how it finds flights, the hotel, the rental car and rides.
- Optional: Drive, for hosts' addresses; a folder of family notes with one page per person (age, medicines, diet, car seat).
- Python 3.9 or later for `tw.py`. No packages to install.

## First trip

Ask your agent something like "help me pack for our trip to Denver next week". It will:

1. Search your mail for bookings and read where you actually stay.
2. Save the matching emails to a file and run [`tw.py extract`](Commands#extract).
3. Read each traveller's page and work out ages at travel, medicines and car seats.
4. List birthdays and US holidays inside the trip ([`tw.py events`](Commands#events)).
5. Write the checklist ([`tw.py render`](Commands#render)) into a trips folder you pick once, then fill in the per-person and local sections.

Correct it in plain words ("the car service is already paid") and it records the fact in the trip file instead of asking again.
