# AVAIL GTFS Conflation Pipeline

This project joins GTFS schedule information to the output of
  AVAIL's RIS/NPMRDS/OSM conflation map.

## A Pipeline of Transparent Transformations

The data transformations are broken down into stages.
Each stage's output is written to its own
  SQLite database[¹](https://www.sqlite.org/aff_short.html) [²](https://www.sqlite.org/appfileformat.html).
This combination of decomposition and transparency
  allows inspection and correction of each stages' output
  before proceeding to the next stage.

## GTFS Specification Resources

See the GTFS [wiki page](https://github.com/availabs/gtfs-conflation-pipeline/wiki/GTFS_Specification)

## Instructions

### Install Node dependencies

```bash
npm install
mv ./node_modules/osrm/profiles/car.lua ./node_modules/osrm/profiles/car.lua.default
cp ./src/osrm_profiles/transit-car-based.lua ./node_modules/osrm/profiles/car.lua
```

### View the yargs script help

```bash
./run --help
```

### Pipeline Stage 1: Load the GTFS data into a SQLite database

```bash
$ ./run load_raw_gtfs_into_sqlite --agency_name cdta --gtfs_zip data/gtfs/cdta/gtfs.zip --output_dir output/cdta
load raw gtfs: 6208.954ms
```

### Pipeline Stage 2: Transform Raw GTFS to GeoJSON

Transform GTFS shapes to GeoJSON LineStrings and GTFS stops to GeoJSON Points.

```bash
$ ./run gtfs_as_geojson --output_dir output/cdta
load gtfs as geojson: 474.325ms
```

### Pipeline Stage 3: GeoJSON Stops and Shapes to GTFS Network Segments

Outputs GTFS shapes as GeoJSON LineStrings segmented at snapped stops.

```bash
$ ./run gtfs_network --output_dir output/cdta
load gtfs network: 19992.788ms
```

### Pipeline Stage 4: SharedStreets conflation of GTFS Transit Network

Run GTFS transit network through SharedStreets with some assistance.
Outputs conflation results.

```bash
$ ./run gtfs_osm_network --output_dir output/cdta
# ... shst logging ...
load gtfs-osm network: 3284747.261ms
```

### Pipeline Stage 5: Extract scheduled bus traffic from Raw GTFS

Extract the scheduled bus traffic the following GTFS tables:

* trips
* calendar
* calendar_dates
* stop_times

```bash
./run scheduled_bus_traffic --output_dir output/cdta
load schduled bus traffic: 6039.573ms
```

### Pipeline Stage 6: Load the AVAIL RIS/NPMRDS/OSM conflation_map

The [npmrds-osm-conflation](https://github.com/availabs/npmrds-osm-conflation)
project outputs a conflation_map SQLite database. This stage extracts the necessary
data from that database so that we can join the GTFS schedule data to the
npmrds-osm-conflation output map.

```bash
$ ./run conflation_map --output_dir output/cdta --conflation_map_sqlite_db npmrds_osm_conflation_map/conflation_map
load OSM/RIS/NPMRDS conflation map: 801791.855ms
```

### Pipeline Stage 7: Join the GTFS shapes to the AVAIL RIS/NPMRDS/OSM conflation_map

Match GTFS shapes to RIS/NPMRDS/OSM conflation map segments.

```bash
$ ./run gtfs_conflation_map_join --output_dir output/cdta
join GTFS shapes to conflation map: 274908.618ms
```

See the output SQLite database's
wiki [page](https://github.com/availabs/gtfs-conflation-pipeline/wiki/gtfs_conflation_map_join)

### Pipeline Stage 8: Join the GTFS scheduled bus traffic data to the AVAIL RIS/NPMRDS/OSM conflation_map

Join the scheduled bus trips data to the RIS/NPMRDS/OSM conflation map segments.

```bash
$ ./run gtfs_conflation_schedule_join --output_dir output/cdta
gtfs_conflation_schedule_join: 125068.536ms
```

See the output SQLite database's
wiki [page](https://github.com/availabs/gtfs-conflation-pipeline/wiki/gtfs_conflation_schedule_join)

