# [DTALite](https://github.com/asu-trans-ai-lab/DTALite/tree/main)
DTALite is an open-source Analysis, Modeling, and Simulation (AMS) library for efficiently macroscopic and mesoscopic traffic assignment based on [GMNS](https://github.com/zephyr-data-specs/GMNS) format.

## Install DTALite
With Python installed (for the most recent versions, the code may not run), run the following code in a command window (cmd).
``` Python
pip install DTALite
```

## Requirements
|Category|Format|Example|
|---|---|---|
|Network|OSM data(`.osm`, `.pbf`) or GMNS|```ohio_columbus_15.pbf``` or ```link.csv```, ```node.csv```|
|TAZ (or POI)|```.shp``` or POI data (extracted by OSM in GMNS format)|```TAZ.shp``` or ```poi.csv```|
|Demand|```.csv```|```demand.csv```|

## Routing & Analyzing Acessibility
### Network Extraction from OSM Data
Convert OSM data into the GMNS format. _This step can be skipped if network files(```link.csv```, ```node.csv```) in the GMNS format have already been obtained through the "[Creating GMNS networks](https://github.com/osu-travelbehavior/gmns/wiki/%08Creating-GMNS-networks)" page._

**INPUT** ```OSM files```

1. Prepare the OSM file (refer to "[Download OSM data](https://github.com/osu-travelbehavior/gmns/wiki/%08Creating-GMNS-networks#:~:text=to%20GMNS%20format.-,Download%20OSM%20data,-Depending%20on%20the)" on the [Creating GMNS networks](https://github.com/osu-travelbehavior/gmns/wiki/%08Creating-GMNS-networks) page).
2. Open the ```Read_OSM_File.py``` file and set the path of the input file in the following line to the path of the prepared OSM file.
```Python
input_file = r"Tempe.osm" # Update this path to match your folder directory
```
3. After configuring ```mode_types``` and ```link_types```, run the script (refer to "[Import OSM data and save output network as .csv](https://github.com/osu-travelbehavior/gmns/wiki/%08Creating-GMNS-networks#import-osm-data-and-save-output-network-as-csv)" on the [Creating GMNS networks](https://github.com/osu-travelbehavior/gmns/wiki/%08Creating-GMNS-networks) page). 

**OUTPUT** ```link.csv```, ```node.csv```, ```poi.csv```

> If you intend to perform the analysis by setting mode_types to `'walk'`, you must update the resulting `link.csv` file as follows for all links:
> * Set the free_speed field to a recommended value of `5`.
> * Set the capacity field to a recommended value of `5400`.
> * Optionally, update the directed field to `0`, if undirected links are needed.

### Traffic Analysis Zone (TAZ) Extraction
DTALite derives travel time and distance between zones based on traffic analysis zones (TAZ). 
_If the analysis is based on POI data, this step should be skipped._

**INPUT** TAZ file in```.shp``` format

1. Prepare the traffic analysis zone (TAZ) data in the form of a polygon shapefile (`.shp`).
2. Check the polygon attributes and identify a field containing unique and identifiable zone IDs. (If the ID values are too large, replace them with simple integers such as 1, 2, 3, ...)
3. Open the `Read_TAZ_Data.py` file and set `shapefile_path` to the folder path containing the TAZ shapefile.
```Python
# Path to your shapefile
shapefile_path = r"/Users/kong/Desktop/gmns_dtalite_columbus_a/SourceData"
```
4. Update the `taz_column` value to the field containing the zone IDs identified in step 2.
```Python
taz_column = "Tract"  # Update this to match your attribute name.
```

5. Run the entire script.

**OUTPUT** `TAZ_centroid.csv`

### POI Aggregation
Aggregate the POI data extracted from OSM to use it in conjunction with traffic analysis zones. _If the analysis is based on TAZ, this step should be skipped._

**INPUT**  ```poi.csv```

1. Prepare the POI data extracted from OSM using the `osm2gmns` package (poi.csv).
2. Open the `POI_Aggregation.py` file and update the `INPUT_CSV` line with the path to the POI data.
```Python
INPUT_CSV = "poi.csv"  # Replace with your actual file path if different
```
3. Run the entire script. It clusters nearby POIs into virtual zones and generates a centroid at the center of each cluster.

**OUTPUT** `poi_aggregated.csv`

> The `poi_aggregated.csv` file consists of the following fields. If you intend to perform POI-based analysis using data other than the POI data extracted from OSM, you can proceed with the subsequent steps by constructing your file according to the field descriptions and conditions below.
> * `name`: The name of the POI. It is not used in subsequent code, so any text can be entered for reference.
> * `osm_way_id`: The original OSM way ID before format conversion. Not used in later code and can be left blank if not using data converted from OSM.
> * `osm_relation_id`: The original OSM relation ID before format conversion. Not used in later code and can be left blank if not using data converted from OSM.
> * `building`: Aggregated information on whether the POI is a building. Not used in later code and can be left blank if not from OSM.
> * `amenity`: Aggregated building type information. Not used in later code and can be left blank if not from OSM.
> * `geometry`: The original geometric shape of the POI. Not used in later code and can be left blank if not from OSM.
> * `centroid`: The centroid in WKT (well-known text) format, recorded as `"POINT (longitude latitude)"`, based on EPSG:4326 - WGS 84 coordinate system.
> * `area`: The original geometric area of the POI. Not used in later code and can be left blank if not from OSM.
> * `area_ft2`: The original area of the POI in square feet. Not used in later code and can be left blank if not from OSM.

### Generating Connectors
A connector is a virtual dummy link used to connect centroids to the actual network. In this step, connectors are generated from the previously created zone centroids.
The appropriate code to run depends on the analysis target (e.g., mode) and the analysis purpose (e.g., traffic assignment, accessibility analysis). Refer to the following descriptions to execute the suitable code accordingly.

**INPUT**  `link.csv`, `node.csv`,`TAZ_centroid.csv` (for TAZ based analysis) or `link.csv`, `node.csv`, `poi_aggregated.csv` (for POI based analysis)

1. For travel time and distance analysis between zones for traffic assignment purposes, use `Connector_Generation.py`. Check and update the paths of the input files in the specified lines.
```Python
current_path = r"/Users/kong/Desktop/gmns_dtalite_columbus_w/Output" # Update this path to match your folder directory

link_file = os.path.join(current_path, "link_.csv")
node_file = os.path.join(current_path, "node.csv")
node_taz_file = os.path.join(current_path, "TAZ_centroid.csv")
```

2. For POI-based travel time and distance analysis using pedestrian paths, use `Connector_Generation_POI_walk.py`. Check and update the paths of the input files in the specified lines.
```Python
# Get current script path
current_path = os.path.dirname(os.path.abspath(__file__))

# File paths
link_file = os.path.join(current_path, "link.csv")
node_file = os.path.join(current_path, "node.csv")
node_poi_file = os.path.join(current_path, "poi_aggregated.csv")
``` 
**OUTPUT**  `activity.csv` , `connector_links.csv`, `link_updated.csv`, `node_updated.csv`

### Traffic Assignment with DTALite
By using DTALite to perform traffic assignment, you can obtain travel distance and time information between each origin-destination pair. Depending on the option settings, route data can also be generated. Based on this information, accessibility measures can be derived.

**INPUT**  `link_updated.csv`, `node_updated.csv`, `setting.csv`, `mode_type.csv`, `demand.csv`, `DTALite_Network_Validator_Main.py`

* The `mode_type.csv` file consists of the following fields (The file `mode_type.csv` is generated during code execution.):
> * `mode_type`: The mode identifier used during GMNS network conversion.
> * `name`: The name of the corresponding transportation mode.
> * `demand_file`: The input demand file name associated with this mode.
> * `vot` : Value of Time.
> * `pce` : Passenger Car Equivalent
> * `occ` : Occupancy, The average number of people per vehicle. Useful for comparing transport efficiency.
> * `dedicated_shortest_path`: Whether to compute the shortest path using only mode-specific links (e.g., bus-only lanes, bike-only paths).

* The `setting.csv` file consists of the following fields (The file `sample_settings.csv` is generated during code execution.):
> * `route_output` : Specifies whether to generate `route_assignment.csv` during execution. (Set it to `1` to activate)

* The `demand.csv` file consists of the following fields. You must define travel demand values for all existing origin-destination zone pairs.
> * `o_zone_id` : The ID of the origin zone.
> * `d_zone_id` : The ID of the destionation zone.
> * `volume` : allocated traffic volume

1. Rename `node_updated.csv` to `node.csv` and `link_updated.csv` to `link.csv`.
2. Check that all input files are prepared and located in the same directory (folder).
3. Open the `DTALite_Test.py` file and run it.

**OUTPUT**
* `od_performance.csv` : Provides travel time, travel distance, and congestion-adjusted travel time for a specific origin-destination pair.
* `link_performance.csv` : Traffic assignment results for each link in the network.
* `inaccessible_od.csv` : Origin-destination pairs for which route search is not possible.
* `route_assignment.csv` : Route search results for each origin-destination pair, including link sequences and node sequences.

# Visualization
For result visualization, you can use GIS software such as QGIS or the NEXTA tool.

## NEXTA
NEXTA is a Windows-only application. 
\[Writing in progress]

