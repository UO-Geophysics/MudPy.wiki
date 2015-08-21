The InSAR scene for this event has about 12 million points. It's not feasible to invert this many points so we must subsample the data. I prefer using the **QuadTree** technique. A good summary of InSAR downsampling methods can be found in Lohman and Simmons (2005). Sadly, there is no QuadTree sampler function in Python so we must do this in Matlab by using the function `qtdecomp`. I have put a matlab script titled `quadtree_los_pisco.m` in the examples folder. Mudpy uses geographic coordinates so make sure you perform the down sampling on a lat/lon file and not one in UTM coordinates.

Before doing the QuadTree decomposition we must make a file with the coordiantes of a polygon outlining the area covered by the data. Again we can use Matlab functions `inpoly` and `impoly`. I have created a Matlab script `insar_paths.m` in the examples folder to interactively select the regions. You can run it as many times as you need, changing the `fout` variable to change the file name for each region, for example for the mainland I set `fout='/Users/dmelgar/Slip_inv/Pisco_insar/data/region_path.txt'` and the run the script, a figure will come up where you can click to select the path, here's a screen shot of what that looks like when you've made the path:

![](https://github.com/dmelgarm/MudPy/blob/master/wiki/insar_path1.png)

If there are more regions (for example the islands) run the script again by changing the output filename, for example set `fout='/Users/dmelgar/Slip_inv/Pisco_insar/data/region_path2.txt'` and now click on the path to go around the island, this is what you should end up with:

![](https://github.com/dmelgarm/MudPy/blob/master/wiki/insar_path2.png)
### References

Lohman, R. B., & Simons, M. (2005). Some thoughts on the use of InSAR data to constrain models of surface deformation: Noise structure and data downsampling. Geochemistry, Geophysics, Geosystems, 6(1).