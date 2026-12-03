# Field Day 2027 Volunteer Signup Burndown

Filled signup slots (confirmed plus tentative, stacked) compared with total volunteer slots over time. The gap between the bars and the line is the number of open slots still to fill. Counts come from the end-of-day state of the [signup master list](volunteer-signup-master-list.md).

```mermaid
---
config:
  themeVariables:
    xyChart:
      plotColorPalette: "#f2b134, #2e8b57, #4a6fa5"
---
xychart-beta
    title "Volunteer Signup Slots"
    x-axis "Snapshot date" ["2026-12-01", "2026-12-02"]
    y-axis "Slots" 0 --> 300
    bar "Confirmed + tentative" [29, 29]
    bar "Confirmed" [7, 8]
    line "Total slots" [275, 279]
```

**Legend:** green = confirmed; gold above green = tentative; blue line = total slots. The confirmed bar is drawn over the combined confirmed-plus-tentative bar, so the visible gold portion is the tentative count.

## Snapshot Data

| Date | Total slots | Confirmed | Tentative | Filled | Open | Filled percent |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2026-12-01 | 275 | 7 | 22 | 29 | 246 | 10.5% |
| 2026-12-02 | 279 | 8 | 21 | 29 | 250 | 10.4% |

## Update Instructions

1. Add at most one row per date, using the master list as it stands at the end of that day. If the date already has a row, replace it.
2. Count every slot row in the master list's signup table. A slot is **tentative** if its name or callsign contains `?`, **confirmed** if it is named without `?`, and **open** if both fields are blank. Completed slots still count by their confirmed or tentative status.
3. Check that confirmed, tentative, and total slots match the master list summary table; Filled = Confirmed + Tentative and Open = Total − Filled.
4. Update the chart from the table: add the date to `x-axis`, Filled to the `Confirmed + tentative` bar, Confirmed to the `Confirmed` bar, and Total to the `Total slots` line. Keep the bar series in that order so confirmed draws on top. Raise the `y-axis` maximum if total slots exceed it.
