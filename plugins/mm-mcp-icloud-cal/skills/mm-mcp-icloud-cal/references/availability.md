# Free time and finding a slot

1. `get_free_busy` with `from`/`to` (and `timeZone` if not the account's). It reads the user's calendars that count for availability (the user sets that per calendar on the account page), including subscriptions such as a work calendar, which are read from their feed.
2. To propose meeting times: `slots` with `durationMinutes`, `earliest`/`latest` (HH:MM, e.g. working hours from the preferences) and `weekdays`.
3. Free count: events marked free, cancelled events, declined invitations. All-day events only block with `includeAllDay: true` (ask when the user has all-day blockers like vacations). Invitations without answer and tentative events count as busy unless `includeTentative: false`.
4. If `partial: true`, some calendars could not be read: say that the free times may be wrong.
5. Availability of other people is not available on iCloud. Offer the user's own free slots to send to the others instead.
