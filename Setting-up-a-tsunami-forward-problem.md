Assuming you already have a rupture model in the form of a .rupt file you prepared yourself or a .inv file from an inversion your goal is to generate displacements on a grid of points on the seafloor. These can be instantaneous or not and in the end you want to create a .dtopo dile to be used with GeoClaw

## Generate grid of points

The number of grid points is restricted by the header file `/src/fk/model.h` by the line `parameter(nlay=20, ndis=4000, nt=4096)`. In this case `ndis=4000` means 4000 points is the maximum allowed. You can change this but then will need to re-compile `fk`.