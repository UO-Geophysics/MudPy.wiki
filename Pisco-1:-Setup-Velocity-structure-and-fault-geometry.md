The first step in any slip inversion is to assume a velocity structure model and a faulting geometry. However, before that we must start by creating a parameter file for an inverse problem. For the Pisco event I've created a template file `pisco_insar.inv.py` in the `examples/pisco` folder.

Open this file and notice the block of code:

```
init=1 #Initalize project
make_green=0 #Compute GFs
make_synthetics=0 #Compute synthetics for a given model at given stations
G_from_file=0# =0 read GFs and create a new G, =1 load G from file
invert=0  # =1 runs inversion, =0 does nothing
```