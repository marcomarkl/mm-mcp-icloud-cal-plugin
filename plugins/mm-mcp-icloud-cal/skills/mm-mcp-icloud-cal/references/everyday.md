# Everyday edits

## Finding an event

- Use `list_events` with `query` (words from title, location, description, categories or attendees) and a window. The default window is today plus 7 days. For "my next dentist appointment" set `to` further out (at most 366 days); for past events move `from` back.
- Several matches: list them briefly (date, time, title) and ask which one is meant. Never pick one yourself for a change or deletion.
- No match: say which window you searched and offer a wider one.

## Changing the time

- A new date or time for the same event is `update_event` with `set.start`; the duration stays. Pass `set.end` or `set.durationMinutes` only when the length changes.
- `move_event` only moves an event to another calendar of the same account; it never changes the time.
- Series need `scope` (`references/recurrence.md`). Meetings with attendees return needs_confirmation (`references/scheduling.md`).

## Alarms

- Set them with `alarms` in `create_event` or in `set` of `update_event`, e.g. `[{ "minutesBefore": 15 }]` or a fixed wall time `at`. `null` removes all alarms.
- Items of the Reminders app are not reachable; offer an event with an alarm instead.

## Creating

- Calendar: the one the user named, otherwise the default from the preferences, otherwise the account's default calendar (`isDefault` in `list_calendars`).
- Always give an end or a duration. Without one from the user, use the duration habit from the preferences, otherwise ask.
- `duplicateWarning` in the result means an event with the same title and start already exists. Tell the user and offer to delete the new one.
