# Field Day 2027 Volunteer Signup Burndown

Stacked line chart of confirmed, tentative, and unfilled signup slots over time. Each line is cumulative, so the band between two lines is that category's count and the top line is total slots. Counts come from the end-of-day state of the [signup master list](volunteer-signup-master-list.md).

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#2e8b57, #f2b134, #4a6fa5"
---
xychart-beta
    title "Volunteer Signup Slots"
    x-axis "Snapshot date" ["2026-12-01", "2026-12-02", "2026-12-03"]
    y-axis "Slots" 0 --> 300
    line "Confirmed" [7, 8, 9]
    line "Confirmed + tentative" [29, 29, 30]
    line "Confirmed + tentative + unfilled (total)" [275, 279, 280]
```

**Legend:** green line = confirmed; gold line = confirmed + tentative (the band above green is tentative); blue line = total (the band above gold is unfilled).

## Snapshot Data

| Date | Total slots | Confirmed | Tentative | Unfilled | Filled percent |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2026-12-01 | 275 | 7 | 22 | 246 | 10.5% |
| 2026-12-02 | 279 | 8 | 21 | 250 | 10.4% |
| 2026-12-03 | 280 | 9 | 21 | 250 | 10.7% |

## Update Instructions

1. Add at most one row per date, using the master list as it stands at the end of that day. If the date already has a row, replace it.
2. Count every slot row in the master list's signup table. A slot is **tentative** if its name or callsign contains `?`, **confirmed** if it is named without `?`, and **unfilled** if both fields are blank. Completed slots still count by their confirmed or tentative status.
3. Check that confirmed, tentative, and total slots match the master list summary table; Unfilled = Total − Confirmed − Tentative.
4. Update the chart from the table: add the date to `x-axis`, Confirmed to the `Confirmed` line, Confirmed + Tentative to the `Confirmed + tentative` line, and Total to the top line. The lines are cumulative; do not plot raw tentative or unfilled counts. Raise the `y-axis` maximum if total slots exceed it.
