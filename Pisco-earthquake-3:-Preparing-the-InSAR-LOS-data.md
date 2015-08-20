The InSAR scene for this event has about 12 million points. It's not feasible to invert this many points so we must subsample the data. I prefer using the **QuadTree** technique. A good summary of InSAR downsampling methods can be found in Lohman and Simmons (2005). Sadly, there is no QuadTree sampler function in Python so we must do this in Matlab by using the function `qtdecomp`. I have put a matlab script titled `quadtree_los_pisco.m` in the examples folder.

### References

Lohman, R. B., & Simons, M. (2005). Some thoughts on the use of InSAR data to constrain models of surface deformation: Noise structure and data downsampling. Geochemistry, Geophysics, Geosystems, 6(1).