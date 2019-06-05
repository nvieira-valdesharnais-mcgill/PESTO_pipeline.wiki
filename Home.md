Before attempting to use this software, it may be useful to read the [final report](https://drive.google.com/open?id=10R10Ti6SwwC2PqRimzIEXdwL4QlpXxpO) we (Nicholas and Valérie) wrote before writing up this guide to see what can be done with this software.

# How to use this software:

The primary two scripts in this software are `PESTO_lib.py` and `lightcurve.py`. The former provides tools which allow you to:
* Take raw PESTO data and correct object images with calibration images (e.g. dome flats)
* Stack images to create reduced data 
* Obtain a world coordinate system (WCS) solution for images using the `astrometry.net` tool 
* Select a source use its world coordinates along with the technique of image segmentation to extract the exposure time, photon counts (with associated errors) and a timestamp (with associated errors) for this source
* Write these results to a results text file or append the results as a row to an existing file 

With large datasets, you can extract these properties for several stacks of images, writing each time to the same results file, and thus obtain all the information needed to produce a light curve. `lightcurve.py` allows you to: 
* Clean up the results files (remove rows where no source is found and other tools described further below)

The latter allows you to p 
Two others, `lib_test.py` and `minima_test.py`, are used to debug and test the software. Running through the function `run_all()` in `lib_test.py` will give you a good idea what functions are at your disposal to solve the inverse problem. Running through `cloud_killer.py` will tell you how we then take the albedo maps inferred from multiple 24h periods and combine them to try and make cloudless albedo maps. 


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