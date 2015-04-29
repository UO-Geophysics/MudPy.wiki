Assuming you already have a rupture model in the form of a .rupt file you prepared yourself or a .inv file from an inversion your goal is to generate displacements on a grid of points on the seafloor. These can be instantaneous or not and in the end you want to create a .dtopo dile to be used with GeoClaw

## Generate grid of points

The number of grid points is restricted by the header file `/src/fk/model.h` by the line `parameter(nlay=20, ndis=4000, nt=4096)`. In this case `ndis=4000` means 4000 points is the maximum allowed. You can change this but then will need to re-compile `fk`.

Anyway, then make a .sta file with the grid points by doing:

```
from mudpy.clawtools import make_grid
make_grid(-76,-71.5,-40,-31,0.1,0.1,'TG','/Users/dmelgar/Slip_inv/maule_gps/data/station_info/seafloorGF.sta')
```

## Generate GFs and synthetics

Now do some text editting to change the .sta file from the previous step into .gflist file (sorry no automation for this yet). Load up `template.fwd.py` from the `run/` folder or a previos `.fwd.py` parameter file.
This will make a .sta file with stations named TG0000, TG0001, etc. between (-76,-40) and (-71.5,-31) at 0.1 degree intervals in latitude and longitude and save it to the specified path