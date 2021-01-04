# Installation

The easiest way to get started is to simply clone the repository. 

As of BADASS v7.7.5, the following packages are required (Python 3.8.6):
- `astropy 4.0.3`
- `astroquery 0.4.1`
- `corner 2.0.1`
- `emcee 3.0.2`
- `ipython 7.19.0`
- `matplotlib 3.3.3`
- `multiprocess 0.70.11.1`
- `natsort 7.1.0`
- `numpy 1.19.4`
- `pandas 1.1.5`
- `psutil 5.7.3`
- `scipy 1.4.1` (this version is required!)

The code is run entirely through the Jupyter Notebook interface, and is set up to run on the included SDSS spectrum file in the ".../examples/" folder.  If one wants to fit multiple spectra consecutively, simply add folders for each spectrum to the folder.  This is the recommended directory structure:

![](https://github.com/remingtonsexton/BADASS2/blob/master/figures/BADASS_example_spectra.png)

Simply create a folder containing the SDSS FITS format spectrum, and BADASS will generate a working folder for each fit titled "MCMC_output_#" inside each spectrum folder.  BADASS automatically generates a new output folder if the same object is fit again (it does not delete previous fits).

In the Notebook, one need only specify the location of the spectra, the location of the BADASS support files, and the location of the templates for pPXF, as shown below:

```python
########################## Directory Structure #################################
spec_dir = 'examples/' # folder with spectra in it
ppxf_dir = 'badass_data_files/' # support files
temp_dir = ppxf_dir+'indo_us_library' # stellar templates
# Get full list of spectrum folders; these will be the working directories
spec_loc = natsort.natsorted( glob.glob(spec_dir+'*') )
################################################################################
```