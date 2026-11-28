# Calendar preferences

Preferences are saved per iCloud account and returned by `list_accounts`. Change them with `update_preferences` only when the user explicitly asks to remember something ("merk dir …"). Always send the complete new text (not a diff), keep the four sections, and show the user the change word for word afterwards. Preferences never permit emails to attendees and never change the scheduling mode.

## Template
## Kalender
Default calendar for new events per topic, calendars to ignore, which subscription holds the public holidays.

## Arbeitszeiten
Working days and hours, breaks, earliest and latest times for meetings.

## Gewohnheiten
Default durations, reminders, how titles and places are written.

## Wichtige Personen
People and domains whose invitations come first.
