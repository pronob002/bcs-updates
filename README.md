# BCS updates feed

`bcs_updates.json` lists recent BCS / PSC notices from the Bangladesh Public Service Commission,
each summarised in one line and checked against the official notice. It is refreshed every day at about 10:00 AM (Bangladesh time).

This repository only holds the data file. Each item links to the official notice, which is the authoritative source.

| Field | Meaning |
|---|---|
| `updated` | When the file was last refreshed (Bangladesh time) |
| `items[].subject` | What the notice is about |
| `items[].details` | Dates, time, place, fees and what candidates must do |
| `items[].urgent` | `true` when candidates must act by a date |
| `items[].date` | Date the notice was published |
| `items[].link` | The official notice |
