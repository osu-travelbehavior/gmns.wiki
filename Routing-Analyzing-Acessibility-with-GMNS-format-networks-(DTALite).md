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
|Network|OSM data(```.pbf```) or GMNS|```ohio_columbus_15.pbf``` or ```link.csv```, ```node.csv```|
|TAZ (or POI)|```.shp``` or POI data (extracted by OSM in GMNS format)|```TAZ.shp``` or ```poi.csv```|
|Demand|```.csv```|```demand.csv```|

## Network Extraction from OSM Data
Convert OSM data into the GMNS format. This step can be skipped if network files(```link.csv```, ```node.csv```) in the GMNS format have already been obtained through the "[Creating GMNS networks](https://github.com/osu-travelbehavior/gmns/wiki/%08Creating-GMNS-networks)" page.

**INPUT** ```OSM files```

1. Prepare the OSM file (refer to "[Download OSM data](https://github.com/osu-travelbehavior/gmns/wiki/%08Creating-GMNS-networks#:~:text=to%20GMNS%20format.-,Download%20OSM%20data,-Depending%20on%20the)" on the [Creating GMNS networks](https://github.com/osu-travelbehavior/gmns/wiki/%08Creating-GMNS-networks) page).
2. Open the ```Read_OSM_File.py``` file and set the path of the input file in the following line to the path of the prepared OSM file.
```Python
input_file = r"Tempe.osm" # Update this path to match your folder directory
```
3. After configuring ```mode_types``` and ```link_types```, run the script (refer to "[Import OSM data and save output network as .csv](https://github.com/osu-travelbehavior/gmns/wiki/%08Creating-GMNS-networks#import-osm-data-and-save-output-network-as-csv)" on the [Creating GMNS networks](https://github.com/osu-travelbehavior/gmns/wiki/%08Creating-GMNS-networks) page). 

**OUTPUT** ```link.csv```, ```node.csv```, ```poi.csv```
