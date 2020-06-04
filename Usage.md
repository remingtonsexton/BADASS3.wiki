# Usage

## Fitting Options
 
```python 
#################################### Options ###################################
# Fitting Parameters
fit_reg       = (4400,5800) # Fitting region; Indo-US Library=(3460,9464)
good_thresh   = 0.0 # percentage of "good" pixels required in fig_reg for fit.
interp_bad    = False # interpolate over pixels SDSS flagged as 'bad' (careful!)
# Outflow Testing Parameters
test_outflows      = True 
outflow_test_niter = 10 # number of monte carlo iterations for outflows
# Maximum Likelihood Fitting for Final Model Parameters
max_like_niter = 10 # number of maximum likelihood iterations
# LOSVD parameters
min_sn_losvd  = 20  # minimum S/N threshold for fitting the LOSVD
################################################################################
```

**`fit_reg`**: *tuple/list of length (2,)*; *Default: (4400,5800) # Hb/[OIII]/Mg1b/FeII region*  
the minimum and maximum desired fitting wavelength in angstroms, for example (4400,7000).  This is passed to the `determine_fit_reg()` function to check if this region is valid and and which emission lines to fit.

**`good_thresh`**: *float [0.0,1.0]*; *Default: 0.0*  
the cutoff for minimum fraction of "good" pixels (determined by SDSS) within the fitting range to allow for fitting of a given spectrum.  If the spectrum has fewer good pixels than this value, BADASS skips over it and moves onto the next spectrum.

**`interp_bad`**: *bool*; *Default: False*
Interpolate over pixels which SDSS flagged as bad due to sky line subtraction or cosmic rays.  Warning: if large portions of the fitting region are marked as bad pixels, this can cause BADASS to crash.  One should only use this if only a few pixels are affected by contamination.  

**`test_outflows`**: *bool*; *Default: True*  
if *False*, BADASS does not test for outflows and instead does whatever you tell it to. If *True*, BADASS performs maximum likelihood fitting of outflows, using monte carlo bootstrap resampling to determine uncertainties, and uses the BADASS prescription for determining the presence of outflows.  Testing for outflows requires the region from 4400 Å - 5800 Å included in the fitting region to accurately account for possible FeII emission.  This region is also required since [OIII] is used to constrain outflow parameters of the H-alpha/[NII]/[SII] outflows.  If all of the BADASS outflow criteria are satisfied, the final model includes outflow components.  The BADASS outflow criteria to justify the inclusion of outflow components are the following:

1. Amplitude metric: ![\cfrac{A_{\rm{outflow}}}{\left(\sigma^2_{\rm{noise}} + \delta A^2_{\rm{outflow}}\right)^{1/2}} > 3.0](https://render.githubusercontent.com/render/math?math=%5Ccfrac%7BA_%7B%5Crm%7Boutflow%7D%7D%7D%7B%5Cleft(%5Csigma%5E2_%7B%5Crm%7Bnoise%7D%7D%20%2B%20%5Cdelta%20A%5E2_%7B%5Crm%7Boutflow%7D%7D%5Cright)%5E%7B1%2F2%7D%7D%20%3E%203.0)
2. Width metric: ![\cfrac{\sigma_{\rm{outflow}}- \sigma_{\rm{core}}}{\left(\delta \sigma^2_{\rm{outflow}}+\delta \sigma^2_{\rm{core}}\right)^{1/2}} > 1.0](https://render.githubusercontent.com/render/math?math=%5Ccfrac%7B%5Csigma_%7B%5Crm%7Boutflow%7D%7D-%20%5Csigma_%7B%5Crm%7Bcore%7D%7D%7D%7B%5Cleft(%5Cdelta%20%5Csigma%5E2_%7B%5Crm%7Boutflow%7D%7D%2B%5Cdelta%20%5Csigma%5E2_%7B%5Crm%7Bcore%7D%7D%5Cright)%5E%7B1%2F2%7D%7D%20%3E%201.0)
3. Velocity offset metric: ![\cfrac{v_{\rm{core}}- v_{\rm{outflow}}}{\left(\delta v^2_{\rm{core}}+\delta v^2_{\rm{outflow}}\right)^{1/2}} > 1.0](https://render.githubusercontent.com/render/math?math=%5Ccfrac%7Bv_%7B%5Crm%7Bcore%7D%7D-%20v_%7B%5Crm%7Boutflow%7D%7D%7D%7B%5Cleft(%5Cdelta%20v%5E2_%7B%5Crm%7Bcore%7D%7D%2B%5Cdelta%20v%5E2_%7B%5Crm%7Boutflow%7D%7D%5Cright)%5E%7B1%2F2%7D%7D%20%3E%201.0)
4. Residual Improvement (ratio-of-variances or "f-test"): ![\cfrac{\rm{Var}^2_{\rm{no\;outflow}}}{\rm{Var}^2_{\rm{outflow}}} > 2.0](https://render.githubusercontent.com/render/math?math=%5Ccfrac%7B%5Crm%7BVar%7D%5E2_%7B%5Crm%7Bno%5C%3Boutflow%7D%7D%7D%7B%5Crm%7BVar%7D%5E2_%7B%5Crm%7Boutflow%7D%7D%7D%20%3E%202.0)
5. Bounds metric: parameters are within their allowed parameter limits.

**`outflow_test_niter`**: *int*; *Default: 10*  
the number of monte carlo bootstrap simulations for outflow testing.  If set to 0, BADASS will not test for outflows.

**`max_like_niter`**: *int*; *Default: 10*  
Maximum likelihood fitting of the region defined by `fit_reg`, which can be larger than the region used for outflow testing.  Only one iteration is required, however, more iterations can be performed to obtain better initial parameter values for emcee.  If one elects to only use maximum likelihood fitting (`mcmc_fit=False`), one can perform as many `max_like_niter` iterations to obtain parameter uncertainties in the similar bootstrap method used to test for outflows.

**`min_sn_losvd`**: *int*; *Default: 10*  
minimum S/N threshold for fitting the LOSVD.  Below this threshold, BADASS does not perform template fitting with pPXF and instead uses a 5.0 Gyr SSP galaxy template as a stand-in for the stellar continuum.

# MCMC & Autocorrelation/Convergence Options

```python
######################### MCMC algorithm parameters ############################
mcmc_fit      = True # Perform robust fitting using emcee
nwalkers      = 100  # Number of emcee walkers; min = 2 x N_parameters
auto_stop     = True # Automatic stop using autocorrelation analysis
conv_type     = 'median' # 'median', 'mean', 'all', or (tuple) of parameters
min_samp      = 2500  # min number of iterations for sampling post-convergence
ncor_times    = 10.0  # number of autocorrelation times for convergence
autocorr_tol  = 10.0  # percent tolerance between checking autocorr. times
write_iter    = 100   # write/check autocorrelation times interval
write_thresh  = 100   # when to start writing/checking parameters
burn_in       = 17500 # burn-in if max_iter is reached
min_iter      = 100   # min number of iterations before stopping
max_iter      = 20000 # max number of MCMC iterations
################################################################################
```

**`mcmc_fit`**: *bool*; *Default: True*  
while it is *highly recommended* one uses MCMC for parameter estimation, we leave it as an option to turn off for faster (but less accurate) maximum likelihood estimation.  If `mcmc_fit=False`, then BADASS performs `max_like_niter` bootstrap iterations to estimate parameter values and uncertainties.  It will then output the best fit values and spectral components is FITS files.

**`nwalkers`**: *int*; *Default: 100*  
number of "walkers" per parameter used by emcee to explore each parameter space.  The minimum number of walkers is 2 x ( # of parameters), set by emcee.

**`auto_stop`**: *bool*; *Default: True*  
if set to *True*, autocorrelation is used to automatically stop the fitting process when a convergence criteria (`conv_type`) is achieved. 

**`conv_type`**: *str*; *Default: "median"*; *options: "all", "median", "mean", list of parameters*  
mode of convergence.  Convergence of 'all' ensures all fitting parameters have achieved the desired `ncor_times` and `autocorr_tol` criteria, while "median" and "mean" only ensure that `ncor_times` and `autocorr_tol` criteria have been met for the median or mean of all parameters, respectively.  A list of valid parameters is also acceptable to ensure specific parameters have achieved convergence even if others have not.  In general "median" requires the fewest number of iterations and is not sensitive to poorly-constrained parameters, and "all" and "mean" require the most number of iterations and are much more sensitive to fluctuations in calculated autocorrelation times and tolerances.  A list of parameters is suitable in cases where one is only interested in certain spectral features.

**`min_samp`**: *int*; *Default: 2500*  
if `auto_stop=True`, then the `burn_in` is the iteration at which convergence is achieved, and `min_samp` is the number of iterations *past convergence* used for posterior sampling (the samples used for histograms and estimating best-fit parameters and uncertainties.  If for some reason the parameters "jump out" of convergence, the `burn_in` will reset and BADASS will continue to sample until convergence is met again.  If emcee completes `min_samp` iterations after convergence is achieved without jumping out of convergence, this concludes the MCMC sampling.

**`ncor_times`**: *int* or *float*; *Default=10*  
The number of integrated autocorrelation times (iterations) needed for convergence.  We recommend a minimum of `ncor_times=2.0`.  In general, it will require more than 2.0 autocorrelation times to calculate the autocorrelation time for a parameter chain.  Increasing `ncor_times` ensures that the parameter chain has stopped exploring the parameter space and is ready to begin sampling for the posterior distribution. 

**`autocorr_tol`**: *int* or *float*; *Default=10*; the percent change in the current integrated autocorrelation time and the previously calculated integrated autocorrelation time.  The `write_iter` determines how often BADASS checks a parameter's integrated autocorrelation time.  In general, we find that `autocorr_tol=5` (a 5% change) is acceptable for a converged parameter chain.  A parameter chain that diverges more than 10% in 100 iterations could still be exploring the parameter space for a stable solution.  A `autocorr_tol=1` (a 1% change) typically requires many more iterations than necessary for convergence. 

**`write_iter`**: *int*; *Default=100*  
the frequency at which BADASS writes the current parameter values (median walker positions).  If `auto_stop=True`, then BADASS checks for convergence every `write_iter` iteration for convergence.

**`write_thresh`**: *int*; *Default=100*  
the iteration at which writing (and checking for convergence if `auto_stop=True`) begins.  BADASS does not check for convergence before this value.

**`burn_in`**: *int*; *Default=47500*  
if `auto_stop=False` then this serves as the burn-in for a maximum number of iterations.  If `auto_stop=True`, this value is ignored.

**`min_iter`**: *int*; *Default=100*  
the minimum number of iterations BADASS performs before it is allowed to stop.  This is true regardless of the value of `auto_stop`.

**`max_iter`**: *int*; *Default=50000*  
the maximum number of iterations BADASS performs before stopping.  This value is adhered to regardless of the value of `auto_stop` to set a limit on the number of iterations before BADASS should "give up."


## Model Options

```python
######################## Fit component options #################################
fit_feii      = True # fit broad and narrow FeII emission
fit_losvd     = True # fit LOSVD (stellar kinematics) in final model
fit_host      = True # fit host-galaxy using template (if fit_LOSVD turned off)
fit_power     = True # fit AGN power-law continuum
fit_broad     = True # fit broad lines (Type 1 AGN)
fit_narrow    = True # fit narrow lines
fit_outflows  = True # fit outflows;
tie_narrow    = False  # tie narrow widths (don't do this)
################################################################################
```

These options are more-or-less self explanatory.  One can fit components appropriate (or not appropriate) for the types of objects they are fitting.  We summarize each component below:

**`fit_feii`**: *Default=True*  
Broad and narrow FeII templates are taken from [Véron-Cetty et al. (2004)](https://ui.adsabs.harvard.edu/abs/2004A%26A...417..515V/abstract) with each line modeled using a Gaussian.  FeII emission can be very strong in some Type 1 (broad line) AGN, but is almost undetectable in Type 2 (narrow line) AGN.

**`fit_losvd`**: *Default=True*  
Stellar line-of-sight velocity distribution (LOSVD) using Penalized Pixel-Fitting ([pPXF](https://www-astro.physics.ox.ac.uk/~mxc/software/#ppxf), [Cappellari et al. (2017)](https://ui.adsabs.harvard.edu/abs/2017MNRAS.466..798C/abstract)) using templates from the [Indo-U.S. Library of Coudé Feed Stellar Spectra](https://www.noao.edu/cflib/) ([Valdes et al. (2004)](https://ui.adsabs.harvard.edu/abs/2004ApJS..152..251V/abstract)) in the optical region 3460 Å - 9464 Å.  This is used to obtain stellar kinematics in spectra with resolvable absorption features, such as stellar velocity and dispersion.  If the S/N of the continuum (determined by the initial maximum likelihood fit) is less than 2.0, then `fit_losvd` is set to `False` by BADASS, since most of the time, trying to fit stellar features with S/N<5.0 produces non-sensical uncertainties.

**`fit_host`**: *Default=True*  
this fits a 5.0 Gyr SSP galaxy template for the maximum likelihood fit.  If it is determined that the S/N of the spectra is too low to fit the LOSVD (S/N<2), then this simple host galaxy template takes the place of the spectral template fitting.

**`fit_power`**: *Default=True*  
this fits a power-law component (steepness decreasing with increasing wavelength) to simulate the effect of the AGN continuum. 

**`fit_broad`**: *Default=True*  
broad permitted emission lines commonly seen in Type 1 AGN.  

**``*fit_narrow*: *Default=True*  
narrow forbidden emission lines seen in both Type 1 and Type 2 AGN, and some starforming galaxies. 

**`fit_outflows`**: *Default=True*  
fitting of blueshifted (or "blue wing") emission in narrow-line features, indicative of outflowing NLR gas.  If `test_outflows=True`, and if BADASS determines that the inclusion of an "outflow" component does not satisfy the outflow criterion (read above), then `fit_outflows` is overridden to `False`.

**`tie_narrow`**: *Default=False*  
tying all narrow-line widths (FWHM) together across the entire wavelength range is a common option in many fitting pipelines.  This is not recommended since different atomic families of lines can have different kinematics (and this is measurable!), however it is included as an option.

Examples of the aforementioned spectral components can be seen in the example fit below:

![](https://github.com/remingtonsexton/BADASS3/blob/master/figures/BADASS_model_options.png)

## Outflow Testing Options

```python
############################# Outflow Test options #############################
# Here one can choose how outflows are fit and tested for 
# Amp. test   : outflow amp. must be N-sigma greater than noise
# FWHM test   : outflow must have greater FWHM than core comp by N-sigma
# VOFF test   : outflow must have a larger offset than core relative to rest;
#               picks out only blueshifted outflows by N-sigma
# Resid. test : there must be a measurable difference in residuals by N-sigma
# Bounds. test: if paramters of fit reach bounds by N-sigma, 
#               consider it a bad fit.
outflow_test_pars={
'amp_test':{'test':True,'nsigma':3.0}, # Amplitude-over-noise by n-sigma
'fwhm_test':{'test':True,'nsigma':1.0}, # FWHM difference by n-sigma
'voff_test':{'test':False,'nsigma':1.0}, # blueshift voff from core by n-sigma
'resid_test':{'test':True,'nsigma':2.0}, # residual difference by n-sigma
'bounds_test':{'test':True,'nsigma':1.0} # within bounds by n-sigma
}
################################################################################
```

*Note*: we turn the `voff_test` option off by default to allow for a range of blueshifted to redshifted outflow components.  If turned on, this test will only select blueshifted outflow components.

## Plotting & Output Options

```python
plot_param_hist = True  # Plot MCMC histograms and chains for each parameter
plot_flux_hist  = True  # Plot MCMC hist. and chains for component fluxes
plot_lum_hist   = True  # Plot MCMC hist. and chains for component luminosities
plot_mbh_hist   = True  # Plot MCMC hist. for estimated AGN lum. and BH masses
plot_corner     = False # Plot corner plot of relevant parameters; Corner plots 
                        # of free paramters can be quite large require a PDF 
                        # output, and have significant time and space overhead, 
                        # so we set this to False by default. 
plot_bpt        = True  # Plot BPT diagram 
write_chain     = False # Write MCMC chains for all paramters, fluxes, and
                        # luminosities to a FITS table We set this to false 
                        # because MCMC_chains.FITS file can become very large, 
                        # especially  if you are running multiple objects.  
                        # You only need this if you want to reconstruct chains 
                        # and histograms. 
```

**`plot_param_hist`**: *Default: True*  
For each free parameter fit by emcee, BADASS outputs a figure that contains a histogram of the MCMC samples, the best-fit values and uncertainties, and a plot of the MCMC chain, as shown below:

![](https://github.com/remingtonsexton/BADASS3/blob/master/figures/BADASS_output_chain.png)

**`plot_flux_hist`**: *Default: True*  
For each spectral component (i.e., emission lines, stellar continuum, power-law continuum, etc.), the integrated flux is calculated within the fitting region.  These fluxes are returned by emcee as metadata 'blobs' at each iteration, and have corresponding MCMC chains and sample histograms as shown above.

**`plot_lum_hist`**: *Default: True*  
For each spectral component (i.e., emission lines, stellar continuum, power-law continuum, etc.), the integrated luminosity is calculated within the fitting region.  These luminosities calculated from flux chains output by emcee.  The cosmology used to calculate luminosities from redshifts is a flat ![$\Lambda$](https://render.githubusercontent.com/render/math?math=%24%5CLambda%24)CDM model with ![$H_0=71$](https://render.githubusercontent.com/render/math?math=%24H_0%3D71%24) km/s/Mpc and ![$\Omega_M=0.27$](https://render.githubusercontent.com/render/math?math=%24%5COmega_M%3D0.27%24). 

**`plot_mbh_hist`**: *Default: True*  
If broad H![$\alpha$](https://render.githubusercontent.com/render/math?math=%24%5Calpha%24) and/or H![$\beta$](https://render.githubusercontent.com/render/math?math=%24%5Cbeta%24) are included in the fit, BADASS will estimate the BH mass from the H![$\alpha$](https://render.githubusercontent.com/render/math?math=%24%5Calpha%24) width and luminosity using the equation from [Woo et al. 2015](https://ui.adsabs.harvard.edu/abs/2015ApJ...801...38W/abstract), and/or the H![$\beta$](https://render.githubusercontent.com/render/math?math=%24%5Cbeta%24) beta width and luminosity using the equation from [Sexton et al. 2019](https://ui.adsabs.harvard.edu/abs/2019ApJ...878..101S/abstract).  Black hole masses are written to the `par_table.fits` file. 

**`plot_corner`**: *Default: False*  
Do you like corner plots? Well here you go.  BADASS will make a full corner plot of every free parameter, no matter how many there are.  Keep in mind that rendering such a large image requires a PDF format and some computational overhead.  Therefore, we set this to *False* by default.  This plot should only be used to assess *how emcee performs in fitting free parameters* and nothing else. 

![](https://github.com/remingtonsexton/BADASS3/blob/master/figures/BADASS_output_corner.png)

**`plot_bpt`**: *Default: True*  
If marrow H![$\alpha$](https://render.githubusercontent.com/render/math?math=%24%5Calpha%24) and H![$\beta$](https://render.githubusercontent.com/render/math?math=%24%5Cbeta%24)emission line components are included in the fit, then BADASS will output a [Baldwin, Phillips & Terlevich (BPT)](https://ned.ipac.caltech.edu/level5/Glossary/Essay_bpt.html) diagnostic figure.  You'll be surprised to see where your Type 1 AGN may end up on this dogmatic approach to classifying AGNs. 

![](https://github.com/remingtonsexton/BADASS3/blob/master/figures/BADASS_output_BPT.png)

**`write_chain`**: *Default: False* 
Write the full flattened MCMC chain (# walkers x # iterations) to a FITS file.  We set this to *False*, because the file can get quite large, and takes up a lot of space if one is fitting many spectra.  One should only need this file if one wants to reconstruct chains and re-compute histograms. 

## Multiprocessing Options

```python
######################## Multiprocessing options ###############################
threads = 4 # number of processes per object
################################################################################

```

**`threads`**: *Default: 4*  
emcee is capable of multiprocessing however performance is system dependent.  For a 2017 multi-core MacBook Pro, 4 simultaneous threads is optimal.  You may see better or worse performance depending on how many threads you choose and your system's hardware, so use with caution! 


## The Main Function

All of the above options are fed into the `run_BADASS()` function as such:

```python
 # Call the main function in BADASS
    badass.run_BADASS(file,run_dir,temp_dir,
                      fit_reg=fit_reg, 
                      good_thresh=good_thresh,
                      interp_bad=interp_bad,
                      test_outflows=test_outflows, 
                      outflow_test_niter=outflow_test_niter,
                      max_like_niter=max_like_niter, 
                      min_sn_losvd=min_sn_losvd,
                      mcmc_fit=mcmc_fit, 
                      nwalkers=nwalkers, 
                      auto_stop=auto_stop, 
                      conv_type=conv_type, 
                      min_samp=min_samp, 
                      ncor_times=ncor_times, 
                      autocorr_tol=autocorr_tol,
                      write_iter=write_iter, 
                      write_thresh=write_thresh, 
                      burn_in=burn_in, 
                      min_iter=min_iter, 
                      max_iter=max_iter,
                      fit_feii=fit_feii, 
                      fit_losvd=fit_losvd, 
                      fit_host=fit_host, 
                      fit_power=fit_power, 
                      fit_broad=fit_broad, 
                      fit_narrow=fit_narrow, 
                      fit_outflows=fit_outflows, 
                      tie_narrow=tie_narrow,
                      outflow_test_pars=outflow_test_pars,
                      plot_param_hist=plot_param_hist, 
                      plot_flux_hist=plot_flux_hist, 
                      plot_lum_hist=plot_lum_hist,
                      plot_mbh_hist=plot_mbh_hist, 
                      plot_corner=plot_corner,
                      plot_bpt=plot_bpt,
                      write_chain=write_chain,
                      threads=threads)
```