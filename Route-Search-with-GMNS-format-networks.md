GMNS is a universal format for network data that allows you to explore paths between given origins and destinations through multiple methods.

# [path4GMNS](https://github.com/jdlph/Path4GMNS)
[path4GMNS](https://github.com/jdlph/Path4GMNS) is a Python engine that can perform path finding and traffic assignment based on GMNS-formatted networks.

## Install path4GMNS
With Python installed (for the most recent versions, the code may not run), run the following code in a command window (cmd).
```
pip install path4gmns
```

## Importing a GMNS network file
```python
import path4gmns as pg
import os
import pandas as pd

os.chdir('/Users/kong/Desktop/code/ohio_columbus_output')
network = pg.read_network()
```
* `read_network`: Import network files within a working directory folder.

## Finding shortest path
```python
network.find_shortest_path(1031, 542, seq_type='link')
```
* `find_shortest_path`: Searches for the shortest path on the network from an origin to an endpoint. Enter the node numbers that make up the network that correspond to the origin and destination of the path you want to search for. You can enter `seq_type` as a `'node'` or `'link'` to set how you want to display route data on your network.
* The route search results are displayed as follows.
```
'distance: 15615.27 mi | link path: 3618;3619;117877;117876;117875;4801;1976;3087;147184;147152;142581;118395;118393;93669;93668;4881;4880;4882;147182;142580;117816;117817;117825;99323;99322;117823;145631;117832;4379;93651;93650;93657;93658;93656;2185;2184;93641;93642;93643;93636;93635;93634;93633;93631;93632;93630;93629;93628;93626;93627;93639;3506;3507;3508'
```
```