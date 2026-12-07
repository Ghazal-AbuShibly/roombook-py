# roombook: project map and booking flow

This map covers how roombook is laid out and what happens when you run `roombook book`. Line numbers match commit `b8db5e2` and will change as the code is edited.

## Project structure

```
pyproject.toml           package metadata; line 12: roombook = "roombook.cli:main"
src/roombook/
  __init__.py
  cli.py                 argparse CLI. Only parses arguments and prints results
  service.py             BookingService: the application behaviour
  rules.py               rules R1–R5 as pure functions (no file access)
  store.py               JsonStore (data/*.json) and MemoryStore (tests)
  models.py              Room and Booking dataclasses, plus JSON conversion
data/
  rooms.json             the rooms (read only)
  bookings.json          every booking, including cancelled ones (rewritten on each save)
tests/
  conftest.py            fixtures (MemoryStore)
  test_rules.py          tests for rules.py
  test_service.py        tests for BookingService
docs/
  specs/0000-booking-rules.md   the source of truth for rules R1–R5
  adr/0001-json-file-storage.md why bookings are stored in JSON files
  issues/                       workshop tasks (001 and 002 are bugs)
  arena/                        workshop material
checkpoints/             patches for catching up on Session 2 (apply.sh)
.github/workflows/ci.yml CI (pytest and ruff)
```

### Layers

```
cli.py ──► service.BookingService ──► rules.validate_booking   (pure)
                     │
                     └──► store.JsonStore ──► data/rooms.json, data/bookings.json
                          store.MemoryStore (in tests)
```

### Key symbols

| File | Symbol | Lines |
|---|---|---|
| cli.py | `MESSAGES` (error code → message) | 12-19 |
| cli.py | `build_parser()` | 22-47 (`book` subcommand: 38-43) |
| cli.py | `main()` | 50-82 |
| service.py | `BookingError` | 12-15 |
| service.py | `UnknownRoom` | 18-19 |
| service.py | `BookingService.rooms()` / `room()` | 27-28 / 30-34 |
| service.py | `BookingService.create_booking()` | 37-60 |
| service.py | `BookingService.cancel_booking()` | 62-69 |
| service.py | `BookingService.list_bookings()` | 71-79 |
| service.py | `BookingService.free_slots()` | 81-99 |
| rules.py | constants (`SLOT_MINUTES`, `MIN_MINUTES`, `MAX_MINUTES`, `DAILY_LIMIT`, error codes, `SATURDAY`) | 10-22 |
| rules.py | `opening_hours()` | 25-29 |
| rules.py | `overlaps()` | 32-34 |
| rules.py | `_on_slot()` | 37-38 |
| rules.py | `validate_booking()` | 41-85 |
| store.py | `MemoryStore` | 11-23 |
| store.py | `JsonStore.__init__` / `load_rooms` / `load_bookings` / `save_bookings` | 27-30 / 32-34 / 36-40 / 42-46 |
| models.py | `Room` (frozen dataclass) | 9-15 |
| models.py | `Booking`, `.day`, `.minutes` | 18-34 |
| models.py | `Booking.to_dict()` / `from_dict()` | 36-45 / 47-57 |

## Booking flow: from `roombook book` to `bookings.json`

Example command:

```
roombook book --room R101 --student 315000111 --start 2026-12-06T12:00 --end 2026-12-06T13:00 --group 3
```

1. **Entry point.** `pyproject.toml:12` maps the `roombook` command to `roombook.cli:main`, which is `cli.py:50`.
2. **Parse the arguments.** `cli.py:51` calls `build_parser().parse_args(argv)`.
   - The `book` subcommand is defined at `cli.py:38-43`: `--room`, `--student`, `--start` and `--end` are required, and `--group` is an int that defaults to 1.
   - The global `--data` option (`cli.py:24`) defaults to `data`.
   - If an argument is missing or invalid, argparse prints usage and exits with code 2.
3. **Create the service.** `cli.py:52` runs `BookingService(JsonStore(args.data))`.
   - `JsonStore.__init__` (`store.py:27-30`) only builds the paths to `rooms.json` and `bookings.json`. No file is read yet.
4. **Dispatch.** The `book` branch at `cli.py:64-71` parses `--start` and `--end` with `datetime.fromisoformat` and calls `svc.create_booking(room, student, start, end, group)`.
5. **`BookingService.create_booking`** (`service.py:37-60`):
   1. `service.py:45`: `self.room(room_id)` → `rooms()` (`:27`) → `JsonStore.load_rooms()` (`store.py:32-34`). This reads `rooms.json` and builds the `Room` objects. If no room has that ID, it raises `UnknownRoom` (`service.py:34`).
   2. `service.py:46`: `self.store.load_bookings()` (`store.py:36-40`). This returns `[]` if the file is missing. Otherwise it parses the JSON and builds each booking with `Booking.from_dict` (`models.py:47-57`).
   3. `service.py:47-54`: builds the new `Booking`. Its `id` is `uuid.uuid4().hex[:8]` and `cancelled` is `False`.
   4. `service.py:55`: `validate_booking(booking, room, existing, group_size)` (step 6).
   5. `service.py:56-57`: if any error codes come back, raises `BookingError(errors)`.
6. **`rules.validate_booking`** (`rules.py:41-85`) checks every rule and returns all the error codes it finds:

   | Rule | Lines | Check | Code |
   |---|---|---|---|
   | R1 opening hours | 52-59 | `opening_hours(day)` is not `None`; the booking starts and ends on the same day; start ≥ opening time; end ≤ closing time | `OUTSIDE_HOURS` |
   | R2 length | 62-63 | end > start, and 30 ≤ minutes ≤ 180 | `BAD_LENGTH` |
   | R2 slots | 64-65 | start and end are on `:00` or `:30` (`_on_slot`) | `NOT_ON_SLOT` |
   | (filter) | 67 | `active` = bookings that aren't cancelled and don't have this booking's ID | — |
   | R3 overlap | 70-74 | another active booking in the same room overlaps (`overlaps`) | `OVERLAP` |
   | R4 daily limit | 77-79 | the student already has ≥ 2 active bookings that day | `DAILY_LIMIT` |
   | R5 capacity | 82-83 | group size > `room.capacity` | `OVER_CAPACITY` |

7. **Save.** `service.py:58` appends the booking to the list, and `service.py:59` calls `JsonStore.save_bookings` (`store.py:42-46`):
   - `:43`: `mkdir(parents=True, exist_ok=True)`
   - `:44`: turns each booking into a dict with `Booking.to_dict()` (`models.py:36-45`). Times are written as `YYYY-MM-DDTHH:MM`.
   - `:45`: `json.dumps(..., ensure_ascii=False, indent=2)` plus a newline.
   - `:46`: `write_text` **overwrites the whole** `data/bookings.json`.
8. **Return and print.** `service.py:60` returns the booking.
   - On success, `cli.py:72` prints `Booked: <id> | <room> | DD/MM HH:MM-HH:MM` and the command exits with 0 (`cli.py:82`).
   - `BookingError` (`cli.py:75-78`): prints `Error <CODE>: <message>` to stderr for each code and exits with 2.
   - `UnknownRoom` (`cli.py:79-81`): prints `no such room: <id>` to stderr and exits with 2.

## Known bugs

### Bug 1 (issue 001): back-to-back bookings are rejected
- **Where:** `rules.py:34`, `overlaps()`: `return a_start <= b_end and b_start <= a_end`
- **Why it's wrong:** the comparison is inclusive, so ranges that only touch (10:00–11:00 and 11:00–12:00) count as overlapping. Spec R3 says back-to-back bookings are allowed.
- **Effect:** `roombook book` returns `OVERLAP` for the adjacent slot. `free_slots()` (`service.py:94-97`) uses the same rule, so `roombook free` doesn't show that slot either.
- **Likely fix:** use strict comparisons (`a_start < b_end and b_start < a_end`).
- **Issue file:** `docs/issues/001-back-to-back.md`

### Bug 2 (issue 002): Friday closing time isn't enforced
- **Where:** `rules.py:25-29`, `opening_hours()`. Only Saturday is handled. Every other day, Friday included, returns 08:00–22:00.
- **Why it's wrong:** spec R1 says Friday hours are 08:00–14:00.
- **Effect:** Friday bookings after 14:00 are accepted, and `roombook free` on a Friday shows free windows until 22:00.
- **Likely fix:** add a Friday case (`weekday() == 4`) that returns `(time(8, 0), time(14, 0))`.
- **Issue file:** `docs/issues/002-friday-hours.md`

### Other weak spots (no issue filed)
- **Lost updates:** the save is read-modify-write with no locking (`service.py:46` → `store.py:46`). If two commands run at the same time, the last one to write wins and the other booking is lost.
- **Bad date input shows a traceback:** `datetime.fromisoformat` at `cli.py:68-69` raises `ValueError`, and `main()` doesn't catch it.
- **`group_size` is passed twice:** it's stored in the `Booking` and also passed to `validate_booking` (`service.py:55`, `rules.py:45,49`). The separate argument takes precedence. That's harmless today but redundant.
- **Rooms are read again in a loop:** `free_slots()` calls `self.room(room_id)` on every iteration (`service.py:95`), so `rooms.json` is re-read for each candidate slot.
