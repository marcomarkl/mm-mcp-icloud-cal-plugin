# mm-mcp-icloud-cal

Plugin **mm-mcp-icloud-cal** mit Konnektor und Skill, beide unter demselben Namen. Das Repo ist öffentlich,
den Konnektor nutzen können aber nur freigeschaltete Personen (Anmeldung mit Mailadresse und Code).
Gebaut aus dem Repo `mcp-cal` (`scripts/plugin-release.sh`), hier nichts von Hand ändern.

## Was der Konnektor kann

Claude arbeitet nur mit den iCloud-Konten, die Sie selbst auf der Kontoseite verbunden haben
(Apple-ID und app-spezifisches Passwort, mehrere Konten möglich).

**Lesen**

- Kalender mit Art (eigen, geteilt, abonniert), Schreibrecht und den iCloud-Besonderheiten
- Termine in einem Zeitraum über alle Kalender, Serien als Einzeltermine, Suche nach Text,
  offene Einladungen; abonnierte Kalender wie Feiertage über deren Feed
- einzelne Termine mit Beschreibung, Teilnehmern und ihren Antworten, Alarmen und Wiederholung
- freie und belegte Zeiten und Vorschläge für freie Zeitfenster (lokal berechnet)
- Änderungen seit einem gemerkten Stand

**Schreiben**

- Termine anlegen, ändern, löschen und in andere Kalender verschieben, auch einzelne Termine
  einer Serie oder „diese und folgende“
- Zeitzonen und ganztägige, mehrtägige Termine ohne Rechenfehler
- Kalender anlegen, umbenennen, umfärben, löschen (nach Bestätigung)
- Fehlgriffe bei Terminen ohne Teilnehmer rund eine Stunde lang rückgängig machen

**Termine mit Teilnehmern**

iCloud verschickt bei jedem Termin mit Teilnehmern sofort Mails (Einladung, Änderung, Absage,
Antwort) und lässt sich davon nicht abhalten. Deshalb zeigt Claude vorher, wer welche Mail
bekommt, und führt die Änderung erst nach Ihrer Zustimmung aus. Auf der Kontoseite können Sie
das je Konto auf „nur Antworten“ oder „keine Termin-Mails“ einschränken.

**Nicht möglich**

- Erinnerungen, Geburtstagskalender, Siri-Vorschläge (über diese Schnittstelle nicht erreichbar)
- Verfügbarkeit anderer Personen, Kalender teilen oder veröffentlichen, Anhänge hochladen
- Termine mit Teilnehmern still ändern
- Ihr app-spezifisches Passwort: Es liegt verschlüsselt auf dem Server und geht nie an Claude.

Was Claude abruft, steht danach in Ihrer Unterhaltung mit Claude.

## claude.ai und Claude Desktop

1. Einstellungen → Customize → Plugins → Add → Add marketplace, `marcomarkl/mm-mcp-icloud-cal-plugin` eintragen.
2. Beim Marketplace „Sync automatically“ einschalten, dann hält sich das Plugin selbst aktuell.
3. Plugin „mm-mcp-icloud-cal“ installieren, im Reiter „Connectors“ des Plugins verbinden und
   mit Mailadresse und Code anmelden.
4. In den Berechtigungen des Konnektors „Termin-Mails auslösen“ nicht auf „Immer erlauben“
   stellen: Diese Abfrage ist Ihre zweite Sicherung, bevor iCloud Mails an andere verschickt.

## Claude Code

```bash
claude plugin marketplace add marcomarkl/mm-mcp-icloud-cal-plugin
claude plugin install mm-mcp-icloud-cal@mm-mcp-icloud-cal
```

Automatische Updates unter `/plugin` → Marketplaces → mm-mcp-icloud-cal einschalten. Den Konnektor
unter `/mcp` anmelden.
