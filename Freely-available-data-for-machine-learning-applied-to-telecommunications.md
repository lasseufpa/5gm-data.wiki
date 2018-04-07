# Reference

If you use any data or code, please cite:

[1] "5G MIMO Data for Machine Learning: Application to Beam-Selection using Deep Learning", Aldebaro Klautau, Pedro Batista, Nuria Gonzalez-Prelcic, Yuyang Wang and Robert W. Heath Jr, ITA'2018 (available at http://ita.ucsd.edu/workshop/18/files/paper/paper_3313.pdf).

# 5GMdata as a SQLlite database (outputs of Stage 2)

## 5GMdata with mmWave (60 GHz) simulated channel data in a V2I setup (see reference)

Name: urban_cannyon_v2i.5gmv1 [download here](https://owncloud.lasseufpa.org/s/wLCtqEYwHiSqMU1). Creation date: Feb. 02, 2018. 

This dataset (see [1]) corresponds to 116 episodes with 50 scenes each. The sampling time (interval among scenes in an episode) was 100 ms. There is 1 transmitter (at the RSU) and up to 10 receivers (on top of cars) per scene. Rename it to episodedata.db to run the 5gm-data scripts without major modifications. This file was created with script [todb.py](https://github.com/lasseufpa/5gm-rwi-simulation/blob/master/todb.py) and can be interpreted, e.g., with [convert5gmv1ToChannels.py](https://github.com/lasseufpa/5gm-data/blob/master/convert5gmv1ToChannels.py).

# 5GMdata as files friendly to machine learning tools (outputs of Stage 3)

[episodedata.db](https://owncloud.lasseufpa.org/s/neWGvGi7jEDfI1v) to read with [db_to_numpy.py](https://gitlab.lasse.ufpa.br/software/python-machine-learning/rwi-simulation/blob/episode/db_to_numpy.py) was generated using [todb.py](https://gitlab.lasse.ufpa.br/software/python-machine-learning/rwi-simulation/blob/episode/todb.py) with 

# Raw data from ray-tracing (Remcom Wireless Insite) simulations

[allresults-09022017.zip](https://owncloud.lasseufpa.org/s/1FKH6atsiEC0vhk) as input.

# Research databases (outdated or not organized)

Simulation with all generated files, so the TFRecord can be recalculated: [rwi-simulation-31012018-full.zip](https://owncloud.lasseufpa.org/s/R1JZaCgebIUjjD8)

* [NPZ](https://owncloud.lasseufpa.org/s/N9mA3BcLgKBi1s8) with the angles of the best path, departure and arrival.
* [NPZ](https://owncloud.lasseufpa.org/s/N7OjJtMD68LnYgK) correctly using calcrxpower `antenna_number = 4`
* [NPZ](https://owncloud.lasseufpa.org/s/swflG2qOTYno9qs) correctly using calcrxpower with `antenna_number = 6`
* [NPZ](https://owncloud.lasseufpa.org/s/8OgxnQJm0p3YLox) correctly using calcrxpower with `antenna_number = 6` and with "full paths"
* [NPZ](https://owncloud.lasseufpa.org/s/EqTo8y3f2YFBEDm) excluding LOS correctly using calcrxpower with `antenna_number = 6` and with "full paths"

# Episodes

* [NPZ](https://owncloud.lasseufpa.org/s/icxWClw9sETc7fL) one episode
