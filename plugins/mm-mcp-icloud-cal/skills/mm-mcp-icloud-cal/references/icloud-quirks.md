# What iCloud does differently

Use these to explain results and errors; the server already handles the technical part.

| Situation | What to tell the user / do |
|---|---|
| Event with attendees changed, moved or deleted | iCloud emails everyone at once and cannot be told not to; always via preview and confirmation |
| Subscribed calendars (holidays, sports, school) | iCloud does not deliver their events over this interface; the server reads the feed itself with `includeSubscribed: true` or `calendarIds`, and in `get_free_busy` when the subscription counts for availability; read-only |
| Reminders, Birthdays calendar, Siri suggestions | Not reachable; Reminders and birthdays live elsewhere at Apple. Do not report as a problem |
| Free/busy of other people | Not available; only the user's own times |
| Sharing or publishing a calendar | Not offered (sends invitations, changes account state); the user does that in the Calendar app |
| Uploading attachments | Not possible; existing attachments are shown read-only |
| Same event twice after moving | Moving creates a copy with a new id and removes the original; if `sourceKept` appears, the original stayed |
| `uid_conflict` | An event with this identity already exists somewhere in the account; do not retry, look it up |
| `etag_mismatch` | Changed elsewhere in the meantime; read it again and reapply |
| `invalid_event_data` | iCloud rejected the data (missing end, end before start, unknown zone); fix the input |
| `credentials_invalid` | The app-specific password is no longer valid (changing the Apple ID password revokes all); new password on the account page |
| `icloud_unavailable` | iCloud is down or slow; not a password problem, not "no appointments"; try later |
| `serverAdjusted` | iCloud changed something on save (e.g. added a default alarm); mention it |
| Task calendars | Tasks created here do not show up in the Reminders app |
