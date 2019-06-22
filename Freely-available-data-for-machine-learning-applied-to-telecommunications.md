# Reference

If you use any data or code, please cite:

[1] "5G MIMO Data for Machine Learning: Application to Beam-Selection using Deep Learning", Aldebaro Klautau, Pedro Batista, Nuria Gonzalez-Prelcic, Yuyang Wang and Robert W. Heath Jr, ITA'2018 (available at http://ita.ucsd.edu/workshop/18/files/paper/paper_3313.pdf).
```
Bibtex entry:
@inproceedings{Klautau18,
  author    = {Aldebaro Klautau and Pedro Batista and Nuria Gonzalez-Prelcic and Yuyang Wang and Robert W. {Heath Jr.}},
  title     = {{5G} {MIMO} Data for Machine Learning: Application to Beam-Selection using Deep Learning},
  booktitle = {2018 Information Theory and Applications Workshop, San Diego},
  pages     = {1--1},
  year      = {2018},
  url       = {http://ita.ucsd.edu/workshop/18/files/paper/paper_3313.pdf}
}
```

# 5GMdata as SQLAlchemy/SQLite databases (outputs of Stage 2)

## urban_cannyon_v2i.5gmv1

Name: `urban_cannyon_v2i.5gmv1` [download here](https://owncloud.lasseufpa.org/s/wLCtqEYwHiSqMU1). Creation date: Feb. 02, 2018. **This link will be fixed soon**

This dataset (see reference [1]) corresponds to mmWave (60 GHz) simulated channel data in a V2I setup. It has 116 episodes with 50 scenes each, totaling 5,800 ray-tracing simulations that led to 41,023 channels between a transmitter and mobile receiver. There is 1 transmitter (Tx, at the RSU) and up to 10 receivers (Rx, antennas on top of cars) per scene. When a receiver is not present in the analysis region, its data is NaN. If all 116 episodes had 50 scenes with 10 valid receivers, the total number of valid Tx / Rx pairs (with a channel characterized by 25 rays) would be 116 x 50 x 10 = 58,000. But there are only 41,023 valid pairs in this dataset given that in some cases the receiver of interest is not within the analysis region (e.g., it turned and is not in the observed street anymore). The sampling time (interval among scenes in an episode) was 100 ms. Tx and Rx antennas are omnidirectional. For each pair of Tx and Rx, the strongest 25 rays were collected. This file was created with script [todb.py](https://github.com/lasseufpa/5gm-rwi-simulation/blob/master/todb.py) and can be interpreted, e.g., with [convert5gmv1ToChannels.py](https://github.com/lasseufpa/5gm-data/blob/master/convert5gmv1ToChannels.py). Rename it to episodedata.db to run the 5gm-data scripts without major modifications. 

# 5GMdata as files in formats friendly to machine learning softwares or further processing (outputs of Stage 3)

## urban_canyon_v2i_5gmv1_rays

Name: `urban_canyon_v2i_5gmv1_rays`. Creation date: Mar. 05, 2018. 

The urban_canyon_v2i_5gmv1_rays dataset was created from urban_cannyon_v2i.5gmv1 using [convert5gmv1ToChannels.py](https://github.com/lasseufpa/5gm-data/blob/master/convert5gmv1ToChannels.py). See more information in the description of urban_cannyon_v2i.5gmv1. The urban_canyon_v2i_5gmv1_rays dataset basically has the information about the 25 rays for each Tx / Rx pair, such that one can e.g. estimate MIMO channels.
The information in urban_cannyon_v2i_5gmv1_rays is split into 116 files, with one episode per file.
 The code [parse_urban_canyon_v2i_5gmv1_rays.m](https://github.com/lasseufpa/5gm-data/blob/master/matlab/parse_urban_canyon_v2i_5gmv1_rays.m) shows how to interpret the dataset.

### Version using HDF5 files (e.g., for Matlab):

`urban_canyon_v2i_5gmv1_rays.hdf5.zip` [download here](https://owncloud.lasseufpa.org/s/wLCtqEYwHiSqMU1) **This link will be fixed soon**

### Version using NPZ files (numPy arrays) for Python:

`urban_canyon_v2i_5gmv1_rays.npz.zip` [download here](https://nextcloud.lasseufpa.org/s/5jaerkazjycbrsC)

# Raw data from ray-tracing (Remcom Wireless Insite) simulations

Some of the ray-tracing simulators outputs (the .p2m output files, etc.) corresponding to urban_cannyon_v2i.5gmv1 are available here: [allresults-09022017.zip](https://owncloud.lasseufpa.org/s/1FKH6atsiEC0vhk). **This link will be fixed soon**

# Research databases (outdated or not organized)
Other Datasets can be find [here](https://nextcloud.lasseufpa.org/s/y3ZFooEB3rnMLD7)

Simulation with all generated files, so the TFRecord can be recalculated: [rwi-simulation-31012018-full.zip](https://owncloud.lasseufpa.org/s/R1JZaCgebIUjjD8) **This link will be fixed soon**

* [NPZ](https://owncloud.lasseufpa.org/s/N9mA3BcLgKBi1s8) with the angles of the best path, departure and arrival.
* [NPZ](https://owncloud.lasseufpa.org/s/N7OjJtMD68LnYgK) using calcrxpower with `antenna_number = 4`
* [NPZ](https://owncloud.lasseufpa.org/s/swflG2qOTYno9qs) using calcrxpower with `antenna_number = 6`
* [NPZ](https://owncloud.lasseufpa.org/s/8OgxnQJm0p3YLox) using calcrxpower with `antenna_number = 6` and with "full paths"
* [NPZ](https://owncloud.lasseufpa.org/s/EqTo8y3f2YFBEDm) excluding LOS and using calcrxpower with `antenna_number = 6` and with "full paths"

* [NPZ](https://owncloud.lasseufpa.org/s/icxWClw9sETc7fL) one episode for testing purposes
