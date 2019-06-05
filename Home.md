Before attempting to use this software, it may be useful to read the two final reports ([first](https://drive.google.com/open?id=11gWzk-upQr7CrBoPw4R-6_hCHLWZUn8H), [second](https://drive.google.com/open?id=18plx2RG3iOkIKztnz_5RzgngR6MMrB8A)) we (Nicholas and Valérie) wrote which describe the development and use of this tool to analyze the transient binary black hole system MAXI J1820+070.

# How to use this software:

The primary two scripts in this software are `PESTO_lib.py` and `lightcurve.py`. The former provides tools which allow you to:
* Take raw PESTO data and correct object images with calibration images (e.g. dome flats)
* Stack images to create reduced data 
* Obtain a world coordinate system (WCS) solution for images using the `astrometry.net` tool 
* Select a source use its world coordinates along with the technique of image segmentation to extract the exposure time, photon counts (with associated errors) and a timestamp (with associated errors) for this source
* Write these results to a results text file or append the results as a row to an existing file 

With large datasets, you can extract these properties for several stacks of images, writing each time to the same results file, and thus obtain all the information needed to produce a light curve. `lightcurve.py` allows you to: 
* Clean up the results files (remove rows where no source is found and other tools described [further below](https://github.com/nvieira-valdesharnais-mcgill/PESTO_pipeline/wiki#lightcurve))
* Plot light curves of these objects using the (corrected) results files
* Use the light curves of alternate sources in the same field to build a weather database and apply a correction to the light curves of the target of interest in order to remove the effects of weather on the light curve
* Obtain Lomb-Scargle periodograms, or simple Fast Fourier Transforms, for the light curves associated with the results files 
* Fit a decaying exponential to the periodograms to correct for Poisson noise 
* Plot false alarm probabilities: the likelihood that some signal in a periodogram could be produced by random Gaussian noise
* Fit up to 6 peaks in a given periodogram 
* Compare the periodograms of different sources 

The `PESTO_lib.py` module makes use of the `datared.py` and `aperturephotometry.py` modules for data reduction and photometry/source detection, respectively. Another script, `PESTO_utils.py`, allows one to examine the headers and other quantities in the .fits files which make up a raw dataset. 

The temporal resolution is the biggest strength of the PESTO instrument, so making hundreds or even thousands of stacks which collectively span an hour or two of observations is the best use of this instrument. However, these scripts do not include tools to automate the process of producing reduced images, detecting a source, etc. for several stacks within some giant dataset. Instead, these scripts must be written to the specifications of the user and the source of interest. However, example scripts which we used when performing our analysis of MAXI J1820+070 and GRB 180618A are included [here.](https://github.com/nvieira-valdesharnais-mcgill/PESTO_pipeline/tree/master/examples)

## Installing the required modules 

`PESTO_lib`, `datared`, and `aperturephotometry` were optimized for use on the `irulan` server of McGill University. This server already contained all of the required modules, except for astrometry.net, which we installed. We assume here that you have access to this server or some other. `lightcurve.py`, conversely, can be used on any machine that has `astropy` (which comes with most scientific python installations, such as anaconda).  

### astrometry.net 

Follow the instructions for installation given [here.](http://astrometry.net/doc/readme.html#installing) If you are on `irulan`, add the following to your .bashrc: 

     export PATH="/sbin/:$PATH"
     export PATH="/data/irulan/astrometry:$PATH"
     export PATH="/data/irulan/astrometry/bin:$PATH"


### Ensuring that iraf works correctly 

The hard part. Mention placement of iraf directory with login.cl, pyraf and uparm in home directory.

## PESTO_lib

A series of helper functions have been written to import EPIC data, compute the forward model as defined in Cowan et al., and compute the Bayesian probabilities required by the `emcee` module which handles all of the MCMC. These are documented [here.](https://github.com/nvieira-mcgill/cloud_killer/wiki/cloud_killer_lib) 

In this section, we instead show everything which can actually be done with `cloud_killer_lib`. We look at the light curve from day 400 of the EPIC data (where day 1 was 13 June 2015) for example. We prepare an 8-slice albedo map. Note that, at present, certain functions can only be used with 6 OR 8-slice albedo maps. 


First, to see the raw EPIC data:
 
    import cloud_killer_lib as ck_lib
    test_date = 400
    ck_lib.EPIC_data(test_date)


This produces a plot of the raw EPIC lightcurve for this date. To perform the actual MCMC and obtain a Markov chain for this day of EPIC data, we set a number of walkers, a number of steps to take, and the number of longitudinal slices in our albedo map:

    nwalkers = 100
    nsteps = 500
    ndim = 8
    chain = ck_lib.make_chain(nwalkers, nsteps, ndim, day=test_date)


Which returns a Markov chain composed of `nwalkers` walkers which take `nsteps` steps in an `ndim`-dimensional albedo-space. We can then plot all of the walkers' paths, to see if the walkers have successfully burnt in.


## lightcurve