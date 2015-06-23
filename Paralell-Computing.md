As of 23/6/15 MudPy supports parallel computing for Green's function calculation only. I'm working right now oin the synthetics and the actual solve step is a medium term project. Everything is built around mpi4py.

## Install mpi4py

This step was a bit cumbersome for me. First try the easy way:

`pip install mpi4py`

If this works you are good to go. For me it didn't, should this be the case for you too then you will need to build from source. First you need to [install openMPI](https://www.open-mpi.org/faq/?category=building#easy-build). Once this is done you can build mpi4py, the instructions are [here](http://mpi4py.scipy.org/docs/usrman/install.html).

## Discover how many CPU's you have
On mac OS type the following at the terminal to determine how many CPUs you have available

`sysctl -n hw.ncpu`

On linux type

`nproc --all`

This number will be the maximum number of processors you can request computation on. For my laptop this is 8.

## Modifying the .inv parameter files

If you already have a `.inv` parameter file you have been using for computation inser the line `ncpus=8` close to the top such that your file looks something like

```
G_from_file=0 # =0 read GFs and create a new G, =1 load G from file
invert=0  # =1 runs inversion, =0 does nothing
###############################################################################

###############           Green function parameters               #############
ncpus=8   #Number of available cores (set to ncpus=1 for serial)
hot_start=0  #Start at a certain subfault number
```

In newer versions of mudpy this argument will be required so se this to at elast `ncpus=1` for serial computation.

You will also need to modify the function call at the end to include the `ncpus` argument like so

```
# Run green functions          
if make_green==1 or make_synthetics==1:
    runslip.inversionGFs(home,project_name,GF_list,tgf_file,fault_name,model_name,
        dt,tsun_dt,NFFT,tsunNFFT,make_green,make_synthetics,dk,pmin,
        pmax,kmax,beta,time_epi,hot_start,ncpus) 
```