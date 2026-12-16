# Power Query transformations

The team checked duplicates and missing values, filled missing holiday labels with "Not a holiday", assigned appropriate column types, normalized seven lowercase postal-code entries and removed five redundant columns.

Selected custom column expressions (Power Query M):

**LOS Band**
```powerquery
if [Length Of Stay] <= 2 then "1-2 days" else if [Length Of Stay] <= 3 then "3 days" else if [Length Of Stay] <= 5 then "4-5 days" else "6+ days (long stay)"
```

**Long Stay**
```powerquery
if [Length Of Stay] > 5 then 1 else 0
```

**Admission Date**
```powerquery
Date.AddDays([Discharge Date], -[Length Of Stay])
```

A fiscal calendar was linked to discharge date. These are documented excerpts, not a complete executable query.
