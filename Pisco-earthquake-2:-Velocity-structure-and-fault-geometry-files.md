Now that the folder structure has been created we need to setup the relevant files for the inversion. Here we will setup the velocity structure file, which contains information on the 1D layered Earth model assumed in the inversion and the fault geometry files.

### Velocity structure

A quick search of the literature reveals that for northern Chile and southern Peru a good 1D model can be found in Husen et al. (1999) which gives P and S wave velocities, that velocity model does **not** include density which is necessary for slip inversion. To compute density we use the empirical relation ρ=0.77+0.32*vVp:

|Thickness (km)|Vs (km/s)|Vp (km/s)|
| ------ | ------ | -------- |
3.0	2.990	5.210	1.727
2.0	3.090	5.370	1.759
2.0	3.190	5.550	1.791
2.0	3.290	5.720	1.823
2.0	3.390	5.890	1.855
4.5	3.440	5.980	1.871
5.0	3.750	6.800	1.970
5.0	3.880	6.810	2.012
5.0	3.940	6.950	2.031
5.0	4.050	6.980	2.066
5.0	4.110	7.110	2.085
5.0	4.180	7.410	2.108
5.0	4.300	7.690	2.146
10.0	4.390	8.050	2.175
10.0	4.730	8.480	2.284
0.0	4.780	8.480	2.300


### References

Husen, S., Kissling, E., Flueh, E., & Asch, G. (1999). Accurate hypocentre determination in the seismogenic zone of the subducting Nazca Plate in northern Chile using a combined on-/offshore network. Geophysical Journal International, 138(3), 687-701.