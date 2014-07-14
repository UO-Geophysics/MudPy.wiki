I've included some sample data from the Mw9 Tohoku-oki earthquake, we'll go here through how to invert it.

1) Create a directory where you will save all your slip inversion projects, for this example we will use `/home/research/slip_inversion`. Create it by typing at the terminal `$ mkdir /home/research/slip_inversion`

2) Navigate to the `${MUD}/run` directory where you will find the template files. Open the inversion parameter file `template.inv.py` in Canopy or in a text editor.

3) Save it to `/home/research/slip_inversion` with a different file name, for example `test01.inv.py`

4) Now we will setup a simple run by modifying the parameters in `test01.inv.py` first you need to define where you will be saving things:

```
home='/home/research/slip_inversion/'
project_name='example1'
run_name='test'
```

5) Now initalize the project file structure. Set the work flags as follows

```
init=1 #Initalize project
make_green=0 #Compute GFs
make_synthetics=0 #Compute synthetics for a given model at given stations
G_from_file=0 # =0 read GFs and create a new G, =1 load G from file
invert=0  # =1 runs inversion, =0 does nothing
```

6) You can now run the program from python or from the terminal, to run from the terminal type:

`python /home/research/slip_inversion/example1.inv.py`

or from ipython or Canopy you can run by typing

`>>> %run /home/research/slip_inversion/example1.inv.py`

You can check that the file tree has been created and that template files can be found in many of the directories. Please note that **re-running the parameter file with `init=1` will clobber everything**. 

7) Unzip and copy the data found in `$MUD/run/example01.zip` into 

`/home/research/slip_inversion/example1/data/waveforms`

8) Explore the data to see what length of Green's functions you will need. Let's use obspy for this, at the terminal type

`>>>from obspy import read`

And read in a data file, for example:

`>>>st=read('/home/research/slip_inversion/example1/data/waveforms/FKS011.kdisp.e')`

This sample data is in SAC format, obspy is smart enough to figure that out and decode the file correctly. Plot the waveform by typing:

`>>>st.plot()`

If the plot does not show you can also type:
```
>>>from matplotlib import pyplot as plt
>>>plt.plot(st[0].times(),st[0].data)
>>>plt.xlabel('Seconds')
>>>plt.ylabel('Displacement (m)')
>>>plt.title('Station FKS011, East Component')
```

You should see something like this:
![](https://raw.githubusercontent.com/dmelgarm/MudPy/master/wiki/fks011.e.png)
Notice the waveform is 300s long. If you look at the other waveforms you'll see they have similar lengths. So we need to setup the inversion parameters to at least this length.

8) Setup the inversion parameters in the parameter file `example1.inv.py`, remember to set `init=0` since we no longer need to initialize. The global variables and action flags should be set as:

```
########                            GLOBALS                             ########
home='/home/research/slip_inversion/'
project_name='example1'
run_name='test'
################################################################################

#####              What-do-you-want-to-do flags, 1=do, 0=leave be          #####
init=0 #Initalize project
make_green=1 #Compute GFs
make_synthetics=1 #Compute synthetics for a given model at given stations
G_from_file=0 # =0 read GFs and create a new G, =1 load G from file
invert=0  # =1 runs inversion, =0 does nothing
###############################################################################
```

Now setup the Green's function computation parameters as 

```
###############            Green function parameters               #############
coord_type=1 # =0 for cartesian, =1 for lat/lon (will use Earth flattening transform)
hot_start=0  #Start at a certain subfault number
model_name='template.mod'   #Velocity model
fault_name='template.fault'    #Fault geometry
station_file='template.sta'    #Station distribution
GF_list='template.gflist'#What GFs are to be computed for each station
tgf_file='tohoku.tgf'
G_name='test1' #Either name of GF matrix to load or name to save GF matrix with
# Displacement and velocity waveform parameters
NFFT=512 ; dt=1.
#Tsunami deformation parameters
tsunNFFT=128 ; tsun_dt=4.0
#fk-parameters
dk=0.1 ; pmin=0 ; pmax=1 ; kmax=20
################################################################################
```

This will produce synthetics that are `NFFT*dt` seconds long. In this case this is 512 seconds, which given the length of our data should be long enough.

9) Run the parameter file once again (refer to step 6) and sit back and relax. The program will first compute Green's functions for 189 subfaults contained in the file

`/home/research/slip_inversion/example1/data/station_info/template.fault`

and 5 stations in the file

`/home/research/slip_inversion/example1/data/model_info/template.sta`

A computation needs to be made for every station/subfault pair. Afterwards the code will compute the synthetic resulting from applying a triangle source time function with rise time defined in the 8th column of the fault file `template.fault` (more on this later)

10) Once the Green's functions and synthetics are done then define the inversion parameters. To be continued...
