The basic outline for this process is in Melgar et al. (2020, JGR) and it is based on Boore (1983, BSSA) and Graves & Pitarka (2010, BSSA). For more details consult those references. Here I will simply outline with code snippets the process using built in MudPy functions.

First import the relevant mudpy modules (and matplotlib for plotting the results at the end)

```
from mudpy.hfsims import windowed_gaussian,apply_spectrum
from mudpy.forward import gnss_psd
import matplotlib.pyplot as plt
```

`windowed_gaussain` simply generates a white noise time series. `gnss_psd` reads the different reference power spectra from file (again see Melgar et al. (2020) for the different noise spectra available. Finally `apply_spectrum` applies the noise spectra, int he frequency domain, tot he white noise time series.

