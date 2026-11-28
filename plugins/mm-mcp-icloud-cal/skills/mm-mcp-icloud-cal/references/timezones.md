# Time zones, travel and all-day events

## Rules
- Pass wall times without offset, like `2026-12-03T10:00`, plus `timeZone` (IANA name such as `Europe/Vienna`, `America/New_York`). Without `timeZone` the account's `defaultTimeZone` applies; the result echoes `timeZoneUsed`.
- "9:00 New Yorker Zeit": `start: "2026-12-03T09:00", timeZone: "America/New_York"`. The event keeps that zone; `list_events` shows it in the user's zone with `eventTimeZone`.
- An offset like `+01:00` is only accepted if it matches the zone; otherwise `offset_mismatch`.
- Times that do not exist because of a clock change fail with `nonexistent_local_time` and suggest valid times; ask the user which one. Times that exist twice (clock goes back) take the earlier one and say `ambiguousLocalTime`.

## All-day and multi-day
- Date only: `start: "2026-12-03"`. For several days use `lastDay` (inclusive): 3. to 5. December → `start: "2026-12-03", lastDay: "2026-12-05"`. `end` would be the day after (exclusive); do not mix both.
- Results show `start`, `end` (exclusive) and `lastDay` (inclusive); tell the user the inclusive range.

## Showing times
List times in the user's zone. If an event has `eventTimeZone`, mention it when it helps ("10:00 bei Ihnen, 4:00 in New York"). `floating: true` means the event has no zone of its own; it is shown in the user's zone.
