# The `gtfs_conflation_schedule_join` SQLite Database

## Tables

### conflation_map_aadt_breakdown

__NOTE: The data in this table is in DRAFT stage.__
More testing and quality checks are needed.

This table contains the pairings between

* GTFS calendar, calendar_dates, and stop_times tables
* and RIS/NPMRDS/OSM conflation map (conflation_map) segments.

| cid | name              | type    | pk | description | references (database.table.column)
|-----|-------------------|---------|----|-------------|------------------------------------|
| 0   | conflation_map_id | INTEGER | 1  | The conflation_map segment ID | conflation_map.conflation_map.id 
| 1   | aadt              | INTEGER | 0  | Scheduled bus annual average daily traffic (AADT) |
| 2   | aadt_by_peak      | TEXT    | 0  | Scheduled bus AADT broken down by time period |
| 3   | aadt_by_route     | TEXT    | 0  | Scheduled bus AADT broken down by route, then by time period |

#### Time Periods

| name  | Description           | Start Time | End Time | Days of Week
|-------|-----------------------|------------|----------|------------------------------------|
| AMP   | AM Peak time period   |  6:00 AM   | 10:00 AM | Weekdays
| MIDD  | Midday time period    | 10:00 AM   |  4:00 PM | Weekdays
| PMP   | PM Peak time period   |  4:00 PM   |  8:00 PM | Weekdays
| WE    | Weekend time period   |  6:00 AM   |  8:00 PM | Weekends
| OVN   | Overnight time period |  8:00 PM   |  6:00 AM | All Days

#### `aadt_by_peak` JSON schema

```bash
$ sqlite3 gtfs_conflation_schedule_join "
    SELECT
        aadt_by_peak
      FROM conflation_map_aadt_breakdown
      WHERE ( conflation_map_id = 184168 )
    ;
  " | jq
{
  "AMP": 37,
  "MIDD": 50,
  "OVN": 25,
  "PMP": 33,
  "WE": 18
}
```

#### `aadt_by_route` JSON schema

```bash
$ sqlite3 gtfs_conflation_schedule_join "
    SELECT
        aadt_by_route
      FROM conflation_map_aadt_breakdown
      WHERE ( conflation_map_id = 184168 )
    ;
  " | jq
{
  "1": {
    "AMP": 15,
    "MIDD": 23,
    "OVN": 12,
    "PMP": 12,
    "WE": 7
  },
  "125": {
    "AMP": 6,
    "MIDD": 7,
    "OVN": 3,
    "PMP": 8,
    "WE": 2
  },
  "712": {
    "AMP": 6,
    "MIDD": 4
  },
  "807": {
    "AMP": 1
  },
  "905": {
    "AMP": 9,
    "MIDD": 16,
    "OVN": 10,
    "PMP": 13,
    "WE": 9
  }
}
```

### Other tables

The other tables in this database contain the intermediary
calculations used to generate the _conflation_map_aadt_breakdown_ table.
