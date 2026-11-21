Family names, medicines, addresses and booking numbers never go into the plugin's own files.

## Where your details live

- The checklist and trip file: the trips folder you choose the first time (recorded in `config.json` in the home folder).
- Private notes: `TRAVELWRIGHT_HOME`, by default `~/.travelwright`.

`tw.py` reads local files and prints to your terminal. It makes no network requests; your agent's own connectors (Gmail, Drive) do the reading.

## The leak test

`tests/test_leak.py` reads `~/.travelwright/leak-terms.txt`, one term per line (names, a street, a medicine), and fails if any tracked file in the repository contains one. Run it before you send a pull request:

```sh
TRAVELWRIGHT_HOME=~/.travelwright python -m unittest discover -s tests
```
<!-- outputs: skip (test run; prints timings) -->

Without the file, the leak test is skipped.
