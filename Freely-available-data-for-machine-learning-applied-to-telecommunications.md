# Reference

If you use any data or code, please cite: "5G MIMO Data for Machine Learning: Application to Beam-Selection using Deep Learning", Aldebaro Klautau, Pedro Batista, Nuria Gonzalez-Prelcic, Yuyang Wang and Robert W. Heath Jr, ITA'2018 (available at http://ita.ucsd.edu/workshop/18/files/paper/paper_3313.pdf).

# Database files already available

OUTDATED: need to correct

Generated with bug usage of [calcrxpower](https://gitlab.lasse.ufpa.br/software/python-machine-learning/rwi-simulation/blob/master/rwisimulation/calcrxpower.py), was using degree angles when radians should be used, also we are not sure on the cos/sin of azimuth and elevation angle.

* From Jan 27-28 weekend: [TFRecord](https://owncloud.lasseufpa.org/s/lEe4g4WyKgTv0GC)
* From Jan 27-30 (include the previous): [TFRecord](https://owncloud.lasseufpa.org/s/4j0FPsz0Vlsv4e5)
* From Jan 27-31 (include the previous): [TFRecord](https://owncloud.lasseufpa.org/s/t3SoD7zdOZmfXw6) [NPZ](https://owncloud.lasseufpa.org/s/TYhK2lZBz29NNoC)

Simulation with all generated files, so the TFRecord can be recalculated: [rwi-simulation-31012018-full.zip](https://owncloud.lasseufpa.org/s/R1JZaCgebIUjjD8)

* [NPZ](https://owncloud.lasseufpa.org/s/N9mA3BcLgKBi1s8) with the angles of the best path, departure and arrival.
* [NPZ](https://owncloud.lasseufpa.org/s/N7OjJtMD68LnYgK) correctly using calcrxpower `antenna_number = 4`
* [NPZ](https://owncloud.lasseufpa.org/s/swflG2qOTYno9qs) correctly using calcrxpower with `antenna_number = 6`
* [NPZ](https://owncloud.lasseufpa.org/s/8OgxnQJm0p3YLox) correctly using calcrxpower with `antenna_number = 6` and with "full paths"
* [NPZ](https://owncloud.lasseufpa.org/s/EqTo8y3f2YFBEDm) excluding LOS correctly using calcrxpower with `antenna_number = 6` and with "full paths"

# Episodes

* [NPZ](https://owncloud.lasseufpa.org/s/icxWClw9sETc7fL) one episode

# New format

[episodedata.db](https://owncloud.lasseufpa.org/s/neWGvGi7jEDfI1v) to read with [db_to_numpy.py](https://gitlab.lasse.ufpa.br/software/python-machine-learning/rwi-simulation/blob/episode/db_to_numpy.py) was generated using [todb.py](https://gitlab.lasse.ufpa.br/software/python-machine-learning/rwi-simulation/blob/episode/todb.py) with [allresults-09022017.zip](https://owncloud.lasseufpa.org/s/1FKH6atsiEC0vhk) as input.

