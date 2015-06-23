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

This number will be the maximum number of processors you can request computation on.

## Modifying the .inv parameter files

If you already have 