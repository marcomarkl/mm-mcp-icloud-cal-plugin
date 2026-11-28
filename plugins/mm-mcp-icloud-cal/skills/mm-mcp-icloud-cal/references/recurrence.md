# Recurring events

## Creating
`create_event` with `recurrence`: `freq` (DAILY, WEEKLY, MONTHLY, YEARLY), optional `interval`, `byDay` (MO…SU, -1FR for last Friday), `byMonthDay`, `byMonth`, and `count` or `until` (not both). `until` as a date includes that day.
Examples: every Monday 9:00 → `freq: WEEKLY, byDay: ["MO"]`; last Friday each month → `freq: MONTHLY, byDay: ["-1FR"]`.

## Which id
- `list_events` returns one entry per occurrence: `id` addresses that occurrence, `seriesId` the whole series.
- Every change or deletion of a recurring event needs `scope`. If the user's words do not settle it ("verschieb den Jour fixe"), ask: nur diesen Termin, diesen und alle folgenden, oder die ganze Serie?

## Scopes
| scope | Effect | Notes |
|---|---|---|
| `occurrence` | Changes or removes only this occurrence (exception in the same series) | Needs the occurrence `id` |
| `following` | Ends the old series before this occurrence and starts a new one from here | New id for the later part (`previousIdInvalid`); not available for meetings with attendees yet |
| `series` | Changes the whole series | Changing the time moves existing exceptions along |

Deleting with `following` at the first occurrence deletes the whole series.

## After changes
Continue with the ids the result returns. `isException: true` marks occurrences that differ from the rule. A changed time of a single occurrence keeps its place in the series (the original date stays its key).
