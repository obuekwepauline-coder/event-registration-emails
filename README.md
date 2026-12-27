# Event registration follow-up

**Platform:** Zapier

Records event registrations and sends an email based on the chosen event.

![Workflow](screenshot.png)

## How it works

1. A new Google Forms response starts the Zap.
2. Two Formatter steps prepare the text, including the first name.
3. A row is created in Google Sheets.
4. After a delay and filter, paths split into Annual Business Summit, Leadership Masterclass, Tech Innovators Conference and a fallback.
5. Each path sends a Gmail message; the Summit path also sends a later follow-up.

**Tools:** Google Forms, Formatter, Google Sheets, Delay, Filter, Paths, Gmail

**Note:** Has an unpublished draft when captured.
