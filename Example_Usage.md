# Example Usage

Given the following data directory structure

```bash
$ tree data/gtfs
data/gtfs
├── cdta
│   └── gtfs.zip
├── centro
│   └── gtfs.zip
├── ja
│   └── gtfs.zip
├── mta
│   └── gtfs.zip
├── nfta
│   └── gtfs.zip
├── nice
│   └── gtfs.zip
├── rgrta
│   └── gtfs.zip
├── sct
│   └── gtfs.zip
└── wcdot
    └── gtfs.zip
```

Running the following

```bash
find data/gtfs -mindepth 1 -type d |
  sort |
  while read -r dir; do
    output_dir="output/$( basename "$dir" )"

    echo "$dir";

    ./run load_raw_gtfs_into_sqlite --gtfs_zip="${dir}/gtfs.zip" --output_dir="$output_dir"
    ./run gtfs_as_geojson --output_dir="$output_dir"
    ./run gtfs_network --output_dir="$output_dir"
    ./run gtfs_osm_network --output_dir="$output_dir"

    echo;
  done
```

will create the following output directory

```bash
$ tree output
output
├── cdta
│   └── sqlite
│       ├── geojson_gtfs
│       ├── gtfs_network
│       ├── gtfs_osm_network
│       └── raw_gtfs
├── centro
│   └── sqlite
│       ├── geojson_gtfs
│       ├── gtfs_network
│       ├── gtfs_osm_network
│       └── raw_gtfs
├── ja
│   └── sqlite
│       ├── geojson_gtfs
│       ├── gtfs_network
│       ├── gtfs_osm_network
│       └── raw_gtfs
├── mta
│   └── sqlite
│       ├── geojson_gtfs
│       ├── gtfs_network
│       ├── gtfs_osm_network
│       └── raw_gtfs
├── nfta
│   └── sqlite
│       ├── geojson_gtfs
│       ├── gtfs_network
│       ├── gtfs_osm_network
│       └── raw_gtfs
├── nice
│   └── sqlite
│       ├── geojson_gtfs
│       ├── gtfs_network
│       ├── gtfs_osm_network
│       └── raw_gtfs
├── rgrta
│   └── sqlite
│       ├── geojson_gtfs
│       ├── gtfs_network
│       ├── gtfs_osm_network
│       └── raw_gtfs
├── sct
│   └── sqlite
│       ├── geojson_gtfs
│       ├── gtfs_network
│       ├── gtfs_osm_network
│       └── raw_gtfs
└── wcdot
    └── sqlite
        ├── geojson_gtfs
        ├── gtfs_network
        ├── gtfs_osm_network
        └── raw_gtfs
```

where the leaves of the tree are SQLite databases.

