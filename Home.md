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

We assume here that you installed iraf correctly. `pyraf` is a Python wrapper which is used to simplify operation of `iraf`. In order to run `PESTO_lib` you will need an `iraf` directory in your **home directory**, with a `login.cl` file and `pyraf` and `uparm` directories inside this directory. You can use the `login.cl` included [here](https://github.com/nvieira-valdesharnais-mcgill/PESTO_pipeline/tree/master/iraf_setup), remembering to change the following lines at the beginning of the file:

     set	home		= "/home/johndoe/iraf/"
     set	imdir		= "/tmp/johndoe/"
     set	cache		= "U_CACHEDIR"
     set	uparm		= "home$uparm/"
     set	userid		= "johndoe"

To match your home directory and user id. 

### astropy, astroquery, photutils 

Installing these is straightforward with `conda`, `pip`, etc. and you likely already have at least `astropy` on your own machine/on whichever server you're accessing. 

## PESTO_lib

This script is object-oriented and contains two classes: the `raw_PESTO_data` object and the `reduced_PESTO_data` object. Let's say you have three directories of data: one containing full-frame images (typically taken by PESTO at the beginning of observations), another containing object images (typically narrow strips of the full frame, with the target source in this strip), and another containing domeflats. 

### WCS solutions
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
* Create the results file and add these quantities to the file as a row of tab-delimited entries, or append them as a new row if the file already exists  

We now have a corrected stack of images. We want to use this full-frame stack to obtain a WCS solution to apply to later stacks. Before obtaining an astrometric solution, we must do the following:


***

**(1)** Examine the **region of interest (ROI) images (not the full-frames)** and determine what region these strips span. For example, our full-frame might be 1024 x 1024 pixels. The ROI might span the strip from 0 to 1024 on the x-axis and 300 to 400 on the y-axis. We'll therefore define, **in python** 

     roi_x = [0,1024]
     roi_y = [300,400]

Note that, if the observatory shifts between taking full frame images and taking ROI images, roi_x and roi_y will need to be adjusted. Unfortunately, this is not indicated in any sorts of headers, and can only be verified via some .fits viewer such as [DS9.](http://ds9.si.edu/site/Home.html) For example, if the ROI images are 40 pixels to the right (+x direction) of the full-frames and 20 pixels below (-y direction), we would instead define

     roi_x = [40, 1064]
     roi_y = [280, 380] 

If we wish to use this WCS solution on the ROI data. **There is usually no offset present**, but it is worth the time to compare full-frame images and object images in DS9. 

**(2)** Determine approximately what area of the sky the images fall on and which [index files](http://astrometry.net/doc/readme.html#getting-index-files) are needed to solve this area of the sky. This can be done in a number of ways: we probably know the approximate RA and Dec of our source interest or the object images themselves might contain headers indicating the RA and Dec at some point in the image. Say our source is at ~ 275.5 +11.6. Once we know these coordinates, we can use the astrometry.net tool `get-healpix` **(on the command line outside of python)** to determine which index files we should download

     get-healpix 275.5 11.6 

This will tell you which index files to download. Wherever `astrometry` has been installed (on `irulan`, in the directory `/data/irulan/astrometry/`), place these index files in the directory `/.../astrometry/data`. 

**(3)** If possible, obtain guesses for the RA and Dec (in degrees), approximate size of the overall image (in degrees), approximate minimum and maximum possible scale of the image (by default, in arcseconds per pixel, but can be set by the user). These quantities can be used to speed up astrometry.net's field solver, but are **not** necessary. 

***

We can now return to python and obtain a WCS solution. We'll first extract the reduced image and create a `reduced_PESTO_data` object:

     name_reduc = "reduced"
     reduced_data = data.extract_reduced_images(target+name, name_reduc)

Which creates the object and sets "/exports/yourobject/reduced/" to be the working directory for any further processing of `object_r_reduced.fits`. We'll now perform astrometric calibration:

     ra_guess = 275.5 
     dec_guess = 11.6
     rad_guess = 0.1  
     min_scale_guess = 0.1 # in arcseconds per pixel
     max_scale_guess = 1.0  

     reduced_data.astrometry(roi_x, roi_y, ra_guess, dec_guess, rad_guess, min_scale_guess, max_scale_guess)

If the field is correctly solved, this will produce a new file, `object_r_reduced_wcs.fits`, which contains all of the information needed for astrometric calibration when later handling the ROI images. **Note the location** of this solution and/or store it somewhere safe, e.g. `/data/yourobject/wcs_solns`.

### Stacking region of interest images and source detection 

For ROI images, the process is the same as outlined above, excluding the WCS solution preparation. In full:  

     import PESTO_lib 

     fullframes = "/data/yourobject/objects" # NOTE 
     domeflats = "/data/yourobject/domeflats"
     location = [fullframes, domeflats]
     imtype = ["object", "calibration"] 
     name = "working_directory"
     target = "/exports/yourobject"
     name_reduc = "reduced"

     data = PESTO_lib.raw_PESTO_data(location, imtype, name, target)
     data.produce_lists()
     data.make_working_directory()

     results = "results_yourobject.txt"
     data.pyraf_reduction(results)
     reduced_data = data.extract_reduced_images(target+"/"+name, name_reduc)

We can now merge our new reduced image file (let's say `object_r_reduced.fits` again) with our previously found WCS solution. If we stored our previous solution as `wcs_soln_yourobject_r.fits` in `/data/yourobject/wcs_solns/`,

     wcs_location = /data/yourobject/wcs_solns/wcs_soln_yourobject_r.fits
     reduced_data.WCS_merge(wcs_location) 

Note that, if we found an offset between the full-frames and the ROI images, these should be passed to `WCS_merge`. If we again have a +40 offset in x, -20 in y (ROI 40 pix to the right of the full-frame and 20 below):

     reduced_data.WCS_merge(wcs_location, delta_x=40, delta_y=-20)

And we can now look for a specific source. We should have a minimum and maximum bound for the RA and Dec of the source we are interested in. Furthermore, we must select a threshold factor which will allow us to declare whether a cluster of pixels is a source. The default for this quantity is 3.0, which ensures that a source in the reduced image must: 
* Be a cluster of at least 7 pixels 
* Have a flux (photon counts at these pixels) larger than the background of the image (computed as the median) **plus** 3.0 times the RMS deviation of the background 

For images with a very high signal to noise ratio, this factor should be larger to avoid picking out erroneous sources. When noise is more significant, the number should be lower. If we have a total exposure time in the stack of 1 s (e.g. a 100-image stack of 10 ms exposures), a reasonable value would be 2.0. We can then perform photometry:

     ra_bounds = [275.0, 276.0]
     dec_bounds = [11.3, 11.9]
     thresh = 2.0
     reduced_data.photometry(ra_bounds, dec_bounds, thresh, results) 

Where the results argument is passed to ensure that the results of photometry are written to the same results file as is used when doing data reduction. The above calls `aperturephotometry.py` and does the following: 

**(1)** Use image segmentation via the module `photutils` to detect all sources in the reduced object image and write the properties of **all** sources such as their centroid position, area, errors on these quantities, etc. to a .csv with a name `segmentation_table_object_r_reduced.csv`. 

**(2)** Save a plot showing both the reduced object image and the results of image segmentation to a .png with the name `segmentationtest_object_r_reduced.png`. 

**(3)** Convert the fluxes of all detected sources to instrumental magnitudes and compare them to the true magnitudes in a catalogue (PanStarrs 1) to obtain the relationship between instrumental and true magnitude and thus obtain the magnitudes of all detected sources

**(4)** Parse all sources for a source within the given RA and Dec bounds. If one is located, the x centroid for its position (in pix), y centroid, source size (area in pixels), flux (photon counts), error on this flux, calibrated magnitudes, and error on this magnitude are added to the row previously begun in the results file. If no valid source is found, the flag NO SOURCE FOUND is added to the row and the row is ended. 

All of these steps yield just one data point for a light curve: the time, error on time, flux (either as photon counts or a magnitude), and error on the flux of a specific source. 

As mentioned, the strength of the PESTO instrument is its exceptional timing resolution. A typical dataset from the instrument might include on the order of 10^5 images with exposures as short as 10 ms. One would then want to create many stacks to yield many points for a light curve. For example, when studying the source MAXI J1820+070, we created stacks of 100 images, each spanning 10 ms for a total stack exposure time of 1 s, and obtained around 5000 data points. This enabled us to produce a light curve with a timebin of size ~ 1 s over an observation period of ~ 1.5 hours. Note that noise is more evident in smaller stacks. This automation is not available in any of the main scripts supplied here. However, the [examples](https://github.com/nvieira-valdesharnais-mcgill/PESTO_pipeline/tree/master/examples) directory includes examples which we used to automate this process, for instructive purposes. 

## lightcurve

This script is object-oriented and allows the user to perform timing analysis on observational data taken by the PESTO camera that has been reduced via tools found in `PESTO_lib.py`. The only external file inputs required are the results files produced by `PESTO_lib.py`. As such, this script can be used off-server as long as the results files are transferred and astropy is installed in the work environment.

### Cleaning up result files

Result files need to be tidied up before any analysis can be performed. First, we remove unneeded lines that may be missing the target, incomplete, or irregular in total images stacked. We then sort the lines in chronological order and correct for a date transition if one occurs. If the lines are already in order and no date transition occurs during observation, these corrections may be omitted. Finally, we fix the first timestamp to zero and adjust all subsequent timestamps in function of this.

     clean_no_source("results.txt","results_temp_1.txt")
     clean_broken_lines("results_temp_1.txt","results_temp_2.txt")
     standardize_stacking("results_temp_2.txt","results_temp_3.txt",num_stacked_images_expected)
     sort_by_timestamp("results_temp_3.txt","results_temp_4.txt")
     correct_day_transition("results_temp_4.txt","results_temp_5.txt")
     set_initial_time_zero("results_temp_5.txt","results_cleaned.txt")

A script to automate these commands may be written if needed. Once the results file has been tidied up, a light curve can be produced from the data.

### Producing light curves

A light curve is a plot of flux as a function of time and is used in transient event analysis. To plot a light curve, we only need to pass in the cleaned results file to the function. By default, the plot color is black. If the user wants to save the plot for later viewing, a file path to save to is also required.

     lightcurve("results_cleaned.txt","lightcurve.jpg")

### Weather corrections 

Weather corrections can be applied to the data if needed. However, this requires alternate sources to compare with the target source. The more numerous the alternate sources, the better the weather correction is likely to be. Additionally, alternate sources must not be inherently fluctuating. To confirm the non-periodicity of their fluxes, relative photometry can be used to compare for such behavior. A function is provided to these ends. A time threshold to define when two timestamps are close enough in value to be considered equivalent is required.

     relative_photometry(threshold_value,"results_cleaned_alt_1.txt",results_cleaned_alt_2.txt,"relative.jpg")

To perform weather corrections, processed and cleaned result files of stable alternate sources must be passed to a function which builds and saved a weather database file for future reference. Corrections are performed under the assumption that the brightest flux in the light curve is the constant incoming flux of the alternate source, and all dimming results from the ongoing weather conditions. As such, a ratio between the observed flux and the expected flux is produced for each timestamp of each alternate source and saved to the weather database.

     build_weather_database("weather_database.txt",["results_cleaned_alt_1.txt","results_cleaned_alt_2.txt"])

Weather corrections are then applied by passing this database to weather correction function. This functions finds for each target timestamp the nearest timestamps for each alternate source and averages their corrective ratios. This average ratio for each target timestamp is then applied to each of the target fluxes. If the nearest timestamp for an alternate source is too far from the target timestamp, the alternate source's ratio is omitted. If there are no timestamps near enough from any alternate source, the target timestamp is not corrected for and instead omitted.

     correct_weather("weather_database.txt", "results_cleaned_target.txt", "results_corrected_target.txt")

Though no functionality for fitting the corrective ratios to a model was implemented, this could be easily incorporated into the weather correction function if desired.

### Detecting quasi-periodic oscillations

Quasi-periodic oscillations (QPOs) is a near-periodic trend of fluxes over time. These can be found by plotting Lomb-Scargle periodograms and analyzing the spread for significant peaks. False alarm levels can be overlaid on the periodogram to help estimate by eye the likelihood that a peak may instead result from Gaussian noise. The frequency spread can be limited to a range if needed, The number of sinusoidal terms in the periodogram model may be specified as well. A Poisson correction can also be applied.

     QPO_detect("results_corrected_target.txt","QPO.png")

Significant peaks found in the periodogram can be fit with a Lorentzian to obtain the QPO's characteristics. A six-Lorentzian fitter is provided and can be easily modified if desired.

# Acknowledgements

We would like to thank Dr. Daryl Haggard of McGill University as our supervisor for this project and for her valuable advice, troubleshooting, review and general input on our work. We would also like to acknowledge François-René Lachapelle (Université de Montréal) and Sylvie Beaulieu (Observatoire du Mont-Mégantic) for providing specifics about the PESTO camera, Dr. Tom Maccarone (Texas Tech University) for his review of our analysis of MAXI J1820+070, Dr. Dustin Lang (Perimeter Institute) and Andy Ramirez-Côté (McGill) for previous work on the photometric correction script. We can be reached at valerie (dot) desharnais (at) mail (dot) mcgill (dot) ca and at nicholas (dot) vieira (at) mail (dot) mcgill (dot) ca if needed.