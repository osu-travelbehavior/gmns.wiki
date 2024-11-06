GMNS is a universal format for network data that allows you to explore paths between given origins and destinations through multiple methods.

# [path4GMNS](https://github.com/jdlph/Path4GMNS)
[path4GMNS](https://github.com/jdlph/Path4GMNS) is a Python engine that can perform path finding and traffic assignment based on GMNS-formatted networks.

## Install path4GMNS
With Python installed (for the most recent versions, the code may not run), run the following code in a command window (cmd).
```
pip3 install path4gmns
```

## Importing a GMNS network file
```python
import path4gmns as pg
import os
import pandas as pd

os.chdir('/Users/kong/Desktop/code/ohio_columbus_output')
network = pg.read_network()
```
`read_network`: Import network files within a working directory folder.

