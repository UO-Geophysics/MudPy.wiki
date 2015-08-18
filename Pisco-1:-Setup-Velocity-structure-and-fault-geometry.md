The first step in any slip inversion is to assume a velocity structure model and a faulting geometry. However, before that we must start by creating a parameter file for an inverse problem. For the Pisco event I've created a template file `pisco_insar.inv.py` in the `examples/pisco` folder.

Open this file and notice the block of code:

```
init=1 #Initalize project
make_green=0 #Compute GFs
make_synthetics=0 #Compute synthetics for a given model at given stations
G_from_file=0# =0 read GFs and create a new G, =1 load G from file
invert=0  # =1 runs inversion, =0 does nothing
```

These are the control flags which determine what gets done when you run a parameter file, for now we are going to initalize the folder structure of a new project so edit the variables:

```
home='/Users/dmelgar/Slip_inv/'
project_name='Pisco_insar'
```

`home` is the folder where you will save all your slip inversions. This folder must already exist, if it doesn't, then create it. `project` will be a folder within your `home` folder that contains all the files and results for this inversion.