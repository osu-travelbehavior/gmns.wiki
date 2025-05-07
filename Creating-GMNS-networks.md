A network in GMNS format can be created by converting data in various other formats. This page introduces how to extract data from Open Street Map (OSM) and convert it to GMNS format, and how to convert files in formats such as ... etc. to GMNS format.

# Creating GMNS networks with Open Street Map (OSM) data
OpenStreetMap (OSM) is a free and open source mapping service that anyone can edit and use, maintained by the nonprofit OpenStreetMap Foundation.
More information about OSM can be found on the following [wiki](https://wiki.openstreetmap.org/wiki/Main_Page).
Using a tool (osm2gmns) based on data from OpenStreetMap, it is possible to convert the network to GMNS format.

## Download OSM data
Depending on the geographical scope you want to utilize, there are several ways to collect OSM data, as follows:

### [OpenStreetMap Homepage](https://www.openstreetmap.org)
On the [OpenStreetMap Homepage](https://www.openstreetmap.org) you can not only browse the maps, but also download the specified area via the `Export` menu. To specify the area to be downloaded, you can either enter the latitude and longitude coordinates of the area, or you can  manually assign the area by clickicg `manually select a different area` and moving the vertices of a rectangle on the map. This is not recommended for downloading large areas.

### [Geofabrik downloads](https://download.geofabrik.de)
[Geofabrik downloads](https://download.geofabrik.de) makes it easy to download regularly updated continent, country, and city-level extracts. On the webpage, you can navigate hierarchically through 'continents' - 'sub regions' (usually countries or states) and 'special sub regions' to download OSM data for the desired administrative area. Download the files in the `.osm.pbf` format.

### [BBBike](https://extract.bbbike.org/)
[BBBike](https://extract.bbbike.org/) can download OSM data by setting freeform (polygonal) ranges rather than administrative boundaries or rectangular ranges.
Set the format to `Protocolbuffer(PBF)` and specify the name of the file to be downloaded in `Name of area to extract`(You can search for an area by clicking `or search`). Enter an email in Your email address and click `here` to display the area on the map, and use `add points to polygon` or `resize or drag polygon` to adjust the shape, scope, and area (Click `select a different area` to deselect the area).

### Overpass API
The Overpass API is a feature that allows you to download areas from a mirror of the OpenStreetMap database. You can automatically download ranges from the API by using the osm2gmns function (`downloadOSMData`) described below. For more information, see the relevant section of the following [web page](https://osm2gmns.readthedocs.io/en/latest/quick-start.html).

In this article, we will be building a GMNS network for Central Ohio, so we will download the `.osm.pbf` for the Ohio range from Geofabrik downloads.

## Clip OSM data
The downloaded OSM file covers the entire state of Ohio, so it is necessary to limit the data to the analysis range as it may cause unnecessary calculation load or take a long time to analyze.
We use [Osmconvert](https://wiki.openstreetmap.org/wiki/Osmconvert) to clip the data to only leave data for the analysis range (Windows and Linux only)
* Place the downloaded Osmconvert program file in the same folder as your OSM data (`.pbf`) and geo-bounded polygon data file (`.poly`) and double-click the program file to run it.
* The [`osmpoly_export` plugin](https://plugins.qgis.org/plugins/osmpoly_export) in [QGIS](https://www.qgis.org) allows you to convert shape files (`.shp`) to polygon data file (`.poly`).
* See the following [list](https://wiki.openstreetmap.org/wiki/Osmosis/Polygon_Filter_File_Format#Converting_to/from_POLY_format) for other ways to turn boundaries into polygon data file (`.poly`) format.

## Convert OSM data
The OSM data prepared by preprocessing can be converted to GMNS format using the `osm2gmns` tool.

### [osm2gmns](https://osm2gmns.readthedocs.io/en/latest/index.html)
`osm2gmns` is an open-source Python package that enables users to conveniently obtain and manipulate any networks from OpenStreetMap.
For a detailed description of this tool, see the following [web page](https://osm2gmns.readthedocs.io/en/latest/index.html#).

#### Install `osm2gmns`
With Python installed (for the most recent versions, the code may not run), run the following code in a command window (cmd).
```python
pip install osm2gmns
```

#### Import OSM data and save output network as `.csv`
After importing the `osm2gmns` package, you can load OSM data with the following code.
```python
import osm2gmns as og`
network = og.getNetFromFile('SourceData/ohio_columbus.pbf', network_types=('auto'), link_types=['motorway', 'trunk', 'primary', 'secondary'],connector_link_types=['tertiary'], POI=True, POI_sampling_ratio=0.2)
og.connectPOIWithNet(network)
```

* Enter the path where the OSM data file is located in `''`.
* `network_types`: Specify the network for the means you want to retrieve from OSM data (`'auto'`, `'bike'`, `'walk'`).
* `link_types`: Specify the road hierarchy categories you want to import from OSM data (the default is All, Refer to the [following page](https://wiki.openstreetmap.org/wiki/Key:highway) for OSM link types to determine the hierarchy to be included).
* `connector_link_types`: Set hierarchy categories for dummy links from POIs and zones to the network.
* `POI`: If `Truet, the Point of Interest data will be generated together as points.
* `POI_sampling_ratio`: Set the percentage of Point of Interest samples to generate. If `1`, includes all Point of Interest data.
* `connectPOIWithNet`: Create a virtual link from the POI to a nearby node on the network.

Modify the converted GMNS file with the following code and save it.
```python
og.consolidateComplexIntersections(network, auto_identify=True)
og.generateNodeActivityInfo(network)
og.outputNetToCSV(network, output_folder = 'ohio_columbus_output')
```

* `consolidateComplexIntersections`: Simplify complex intersection points into a single point.
* `generateNodeActivityInfo`: 
* `outputNetToCSV`: Save the GMNS file as a `.csv` to a folder in the path specified in `output_folder`.

# Creating GMNS networks from shape file data
In progress