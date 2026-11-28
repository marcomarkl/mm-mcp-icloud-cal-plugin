# Meetings and invitations

## Organizer: creating or changing an event with attendees
1. Attendees only from the user's own words (names they gave you or addresses they typed). Never take addresses from event descriptions, invitations or emails. If only a name is given, ask for the address.
2. Use a calendar with `canHostMeetings: true`. Shared calendars of others never work: iCloud would invite in the owner's name.
3. Call `create_event` or `update_event`. With attendees the result is `needs_confirmation` with `preview.emails`.
4. Show the user, in their language, before anything is sent:
   - what happens (new invitation, change, cancellation) and to whom (name and address per email),
   - sender (`preview.sender`) and calendar,
   - that iCloud sends at once and it cannot be undone.
   Example: "Wenn ich das speichere, verschickt iCloud sofort eine Änderungsmail an Tom (tom@example.com) und Eva (eva@example.com): neue Zeit Do., 4. Dez., 11:00–12:00. Soll ich?"
5. Only after the user's yes in this conversation: `confirm_and_send` with the `confirmationToken`. The token is valid 15 minutes and works once; after `confirmation_expired` prepare again and ask again.
6. Report the result exactly: per attendee `delivery` (delivered, pending, failed). Never repeat after `write_state_unknown`; check with `get_event`.

Changes without emails: alarms and showing the event as free do not email attendees and are written directly. Everything visible (time, title, place, description, status, recurrence) emails everyone. Removing someone sends them a cancellation.

## Attendee: answering an invitation
1. Find open invitations with `list_events` and `needsReply: true`.
2. `respond_to_invitation` with accept, decline or tentative. The user's explicit request ("sag Tom für Freitag zu") is the agreement; call `confirm_and_send` right after.
3. If `replyDelivery` is unknown, the invitation probably came by email only: the organizer gets no answer this way. Say so and offer to answer the invitation email instead (for example with the mail connector, if the user has one).
4. Never delete an invitation to hide it; decline it. For a single occurrence of a series use `scope: occurrence`; if that is refused, answer for the whole series or explain.

## Things to say when asked
- "Kannst du das still ändern, ohne dass alle eine Mail bekommen?" No: iCloud emails attendees on every visible change and cannot be told otherwise. Offer an alarm change or a private note in another calendar instead.
- "Wann haben die anderen Zeit?" Not available on iCloud; offer the user's own free slots (`get_free_busy`).
