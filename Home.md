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

We assume here that you installed iraf correctly. `pyraf` is a Python wrapper which is used to simplify operation of `iraf`. In order to run `PESTO_lib` you will need an `iraf` directory in your **home directory**, with a `login.cl` file and `pyraf` and `uparm` directories inside this directory. You can use the `login.cl` included here, remembering to change the following lines at the beginning of the file:

     set	home		= "/home/johndoe/iraf/"
     set	imdir		= "/tmp/johndoe/"
     set	cache		= "U_CACHEDIR"
     set	uparm		= "home$uparm/"
     set	userid		= "johndoe"

To match your home directory and user id. 

## PESTO_lib

This script is object-oriented and contains two classes: the `raw_PESTO_data` object and the `reduced_PESTO_data` object. Let's say you have three directories of data: one containing full-frame images (typically taken by PESTO at the beginning of observations), another containing object images (typically narrow strips of the full frame, with the target source in this strip), and another containing domeflats. 

First, we'll build the WCS solution that will later be used for all astrometric calibration. We build a `raw_PESTO_data` object:

     import PESTO_lib 

     fullframes = "/data/yourobject/fullframes/"
     domeflats = "/data/yourobject/domeflats/"
     location = [fullframes, domeflats]
     imtype = ["object", "calibration"] # the image type for each directory
     name = "working_directory"
     target = "/exports/yourobject/"

     data = PESTO_lib.raw_PESTO_data(location, imtype, name, target)
     
Several things can be done with this `data` object. To see properties of the object with `PESTO_utils`, import the module and use any of its functions on the `data` object. We'll stick to `PESTO_lib` and make the preparations necessary for image stacking:

     data.produce_lists()
     data.make_working_directory()

The first call makes lists of which files in the `fullframes` directory (which contains object images) and `domeflats` directory (which contains calibration images) correspond to which filter (g, r, i or z). The second call produces a working directory in the `target` directory defined above with the name `name`. This directory is populated with the files in your `iraf` directory (if correctly placed in your home directory), the .fits files in both of the image directories, and .txt files of the form `object_list_r.txt` and `r_list.txt`. The former contains a list of all of the full frame images in the r band and the latter contains a list of all the calibration images in the r band. These lists will be read by `pyraf` when stacking images. 

For simplicity, we will assume that your data was taken in only one filter, the r band. If this is not the case, the following steps are carried out in each band in parallel. We'll make a reduced (stacked) object image: 

     data.pyraf_reduction(results_file="fullframe_results.txt")

Where the `results_file` argument is optional and defaults to `results.txt`. This will run the script `datared.py`, which will do the following:
* Stack the calibration images into one large calibration image
* Subtract this calibration image from each of the object images 
* Stack these corrected object images into one single reduced image, and save this file to `object_r_reduced.fits`
* Compute the number of object images stacked, the total exposure time of the stack (the sum of individual exposures) in ms, the error on this sum, the time of observation for the stack (mean of the timestamp of each object image), and the error on this time 
* Add these quantities to the results file as a row of tab-delimited entries  







## lightcurve