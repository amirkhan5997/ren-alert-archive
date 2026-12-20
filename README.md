# Ren Alert Archive

A private, append-only collection of the scheduled research and career alerts Ren sends Amir, together with the full reports behind those emails.

## What is collected

- **Research morning briefs** — the exact email text, plus the full Reports 1, 2, 3, 5, and 6 for each day.
- **Career Intelligence daily briefs** — the exact email text, plus the full A–H source report.
- **Weekly Career Intelligence Reviews** — the exact email text, plus the saved review copy.
- **Monthly Graduation Readiness Assessments** — the exact email text, plus the saved assessment copy, beginning with the first monthly edition.

The research and career streams remain in separate folders, matching their separate email delivery.

## Layout

```text
emails/
  research-morning-brief/YYYY/MM/YYYY-MM-DD.md
  career-daily/YYYY/MM/YYYY-MM-DD.md
  career-weekly/YYYY/MM/YYYY-MM-DD.md
  career-monthly/YYYY/MM/YYYY-MM.md
reports/
  research/YYYY/MM/YYYY-MM-DD/report-*.md
  career-daily/YYYY/MM/YYYY-MM-DD.md
  career-weekly/YYYY/MM/YYYY-MM-DD.md
  career-monthly/YYYY/MM/YYYY-MM.md
INDEX.md
```

## How appending works

A daily archive sync runs after the 09:00 Eastern emails. It retrieves the exact sent email bodies from Muse Mail, copies that day's full source reports, regenerates `INDEX.md`, and commits only new dated files plus the updated index. If a GitHub write approval is not completed, the built files remain pending locally and are included in the next sync rather than being lost.

Initial backfill begins with the first morning-brief email on 10 December 2026. Full research report files begin on 11 December 2026, when that file-based system started; career reports begin on 13 December 2026. Earlier chat-only digests are not reconstructed here.

This repository is private because the alerts contain personal career strategy, deadlines, and research priorities.
