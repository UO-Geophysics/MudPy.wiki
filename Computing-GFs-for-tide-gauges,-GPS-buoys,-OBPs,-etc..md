This is not nearly as streamlined as for the other data types and could you use some refactoring. Currently it's a 3 stage process

1. Produce displacement GFs and synthetics for a grid of seafloor points.
1. Assemble those GFs into GeoClaw dtopo files for the seafloor deformation associated with each subfault.
1. Make a system call and run one GeoClaw simulation for each subfault.

#### 1. Produce displacement GFs and synthetics for a grid of seafloor points

Nothing mysterious about this, make a grid of points on the seafloor, regular or irregular, then create a `.gflist` file for those points and request displacement waveform GFs and synthetics the same way you would for a regular inversion

#### 2. Assemble those GFs into GeoClaw dtopo files for the seafloor deformation associated with each subfault.

For this step use `mudpy.inverse.make_tgf_dtopo`. It's almost an exact copy of `forward.move_seafloor` which is used to produce GeoClaw `.dtopo` files for tsunami initial conditions. Here you need to create a strike-slip and dip-slip `.dtopo` file for each subfault. Check out the [setting up a seafloor forward model](https://github.com/dmelgarm/MudPy/wiki/Setting-up-a-seafloor-motion-forward-problem) wiki for more information. Youw ill need to assemble a coastline file and topography gradient files for the advection effect. Once you ahve these you can run `make_tgf_dtopo`