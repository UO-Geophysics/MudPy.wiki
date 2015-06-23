As of 23/6/15 MudPy supports parallel computing for Green's function calculation only. I'm working right now oin the synthetics and the actual solve step is a medium term project. Everything is built around mpi4py.

## Install mpi4py

This step was a bit cumbersome for me. First try the easy way:

`pip install mpi4py`

If this works you are good to go. If not you will need to build from source the instructions are [here](http://mpi4py.scipy.org/docs/usrman/install.html). You first need to [install openMPI](https://www.open-mpi.org/faq/?category=building#easy-build)