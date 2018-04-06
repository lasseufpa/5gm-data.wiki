# Reference

Suggested reading: "5G MIMO Data for Machine Learning: Application to Beam-Selection using Deep Learning", Aldebaro Klautau, Pedro Batista, Nuria Gonzalez-Prelcic, Yuyang Wang and Robert W. Heath Jr, ITA'2018 (available at http://ita.ucsd.edu/workshop/18/files/paper/paper_3313.pdf).

# Basic information

The motivation is having signals and channels used in telecommunications to perform machine learning (ML). The adopted process is as follows: Python code repeatedly invokes both a traffic simulator (SUMO) and a ray-tracing simulator (Remcom Wireless InSite) to obtain raw data, for example, representing MIMO channels. The simulations with SUMO and InSite compose the first stage of the process, as depicted in the block diagram below. In the second stage, the raw data is organized into a 5GMdata database (we use SQLAlchemy - https://www.sqlalchemy.org with SQLite) according to the target application, which can be channel estimation, beam training, etc. A third (we call it post-processing) stage is to convert the 5GMdata into a format suitable for machine learning. The fourth stage regards running the ML experiment using, e.g., deep learning with Keras.

![5GM data generation process](https://github.com/lasseufpa/5gm-data/blob/master/documentation/block-diagram.png)

We provide code for executing all 4 stages, and also some of the generated datasets to promote reproducible research. The user may simply use the datasets, skipping all stages but the fourth or using his/her own ML code. The provided data can be in 5GMdata format (output of stage 2) or in a format convenient for Python (numPy arrays in a .npz file) and Matlab (hdf5 files), as the output of stage 3. The information provided here concerns all stages but someone that wants to simply use a given dataset can jump directly to its URL.

# Summary of code organization

All related projects start with prefix 5gm at Github. The scripts that concern interaction with Remcom Wireless Insite (RWI) are identified by the acronym rwi and are used in stage 1. For example, the 5gm-rwi-parsing project has code to automatically parse the output of a ray-tracing simulation.
To execute the whole process:

1) simulation.py => located in the 5gm-rwi-simulation Github project, it repeatedly calls the traffic simulator SUMO and ray-tracing tool InSite. Before running it, make sure you edit the config.py and inform the correct path for key files

2)  todb.py => located in the 5gm-rwi-simulation Github project, it converts from raw data to a database (organizes 5GMdata as a SQLAlchemy database)

3)  convert5gmv1ForBeamSelectionInPython.py (old db_to_numpy.py) => located in the 5gm-data Github project, it performs post-processing of the data, creating data structures that can be used for machine learning. Modifying this code, other data structures and signal processing can be obtained

4) XX.py => located in XX, as an example of application.

# Getting started: Installation

This assumes the steps required for all 4 stages in the process, including running the ray-tracing and traffic simulators. As mentioned, one can simply use the provided datasets.

All the configuration was tested on OS X 10.13.2 and ArchLinux with Kernel 4. But if the dependencies are installed on Windows it should also work. The easiest way on Windows is to have Windows 10 and install the "Linux subsystem" that Microsoft provides (instructions at https://docs.microsoft.com/en-us/windows/wsl/install-win10). In this case, to have access to files in both systems (Windows and its Linux subsystem), when creating files on "Linux", use the Windows file system (for example: /mnt/c or /mnt/d on Linux for C:\ and D:\ on Windows, respectively).

It is assumed that Python 3 is used. You can see if Python is installed issuing the command `python` or `python3`. You will also need pip to install software (or pip3, which can be installed with `sudo apt install python3-pip` for example).

It is advised to run the commands bellow inside a Python virtualenv. See [virtualenvwrapper install](https://virtualenvwrapper.readthedocs.io/en/latest/install.html) for installation. If you will not be using virtualenvwrapper you can skip the next commands session.

```bash
# create a virtualenv to work on
mkvirtualenv -p python3 insite
# if you close the terminal, when restarting later on, run the command below to get back into the virtualenv
workon insite
```

Download and install the project rwisimulation

To create the database to run the experiment clone the following project: [rwisimulation](https://github.com/lasseufpa/5gm-rwi-simulation). The following commands can be issued:

```bash
# Choose a folder and cd to that folder, which is assumed here to be /home/myname
cd /home/myname
git clone https://github.com/lasseufpa/5gm-rwi-simulation
cd 5gm-rwi-simulation
```

After retrieving the code, to properly install 5gm-rwi-simulation and its dependencies in your computer, issue the following command:
```bash
python setup.py install
```
The setup.py script will automatically install 5gm-rwi-simulation mandatory dependencies (such as 5gm-rwi-parsing) in your virtual environment (e.g., at folder /home/myname/.environments/insite/lib/python3.5/site-packages/). See additional details in the cheatsheet in the bottom of this page.

(Obs: in case you are using both Windows 10 and Linux (subsystem), you need to issue the installation commands on the system that you will use to execute the code.)

Some users may want to simply invoke InSite and, in this case, the following dependencies are not needed. But for a complete install, that enables you to run all scripts, issue:
```bash
pip install tensorflow Shapely sqlalchemy h5py
```

For flexibility on dealing with mobility of users (cars, etc.), the open source SUMO is needed. Its installation instructions are provided at http://www.sumo.dlr.de/userdoc/Installing.html
In summary, the commands are:
```bash
# for Ubuntu
sudo add-apt-repository ppa:sumo/stable
sudo apt-get update
sudo apt-get install sumo-tools
```
To check the installation, you can try to invoke sumo from command line (on Windows, the executable is sumo.exe and sumo on Linux). For other command line applications in Sumo's package, see http://www.sumo.dlr.de/userdoc/Basics/Using_the_Command_Line_Applications.html

It is assumed that InSite is properly installed and its command line tools are in your system PATH. InSite GUI runs only on Windows but we use its tools wibatch and calcprop from a Linux command line.

# After Installation: Running

## Stage 1: Running the ray-tracing and traffic simulators

To run the simulation, a config file is needed, an example is provided in the 5gm-rwi-simulation's "example_working" folder. Take a look at it and configure for using your paths.
Use your favorite (ASCII) text editor (notepad, vi, etc.) to edit config.py. Make sure the `wibach_bin` variable in `config.py` matches your InSite paths and similar things.
Once you configure the paths and how you want to run the simulation, execute `rwi-simulation` with the following (or similar) commands:
```bash
cd example_working
# assuming you are inside the `example_working` directory, set PYTHONPATH so `config.py` can be found
# Find your SUMO's tools folder and also add it to PYTHONPATH
PYTHONPATH=$(pwd):/usr/share/sumo/tools/:$PYTHONPATH rwi-simulation
```

The command above is doing two things: updating the PYTHONPATH environment variable such that the current folder (obtained with the pwd command) is the first in the path and invoking the "executable" rwi-simulation, which is located for example at 
 /home/myname/.environments/insite/bin/rwi-simulation (this is a Python strategy).

## Stage 2: Organizing raw data into a 5GMdata database

When finished, the results can be stored in an SQLite database (`episodedata.db`). 
Go to the folder of the project 5gm-data and use the command:
```bash
cd 5gm-data
PYTHONPATH=$(pwd)/example_working:$PYTHONPATH python todb.py
```

## Stage 3: Converting the database into a file suitable to machine learning packages such as Keras

The database can then be used to further process the data, and generate a binary NumPy file for example. The script `db_to_numpy.py` is an exhaustive example of reading almost all the data in the database and saving it to a binary file. It works as a reference for accessing the data. Another useful description of the database is available reading the code in `save5gmdata.py`.

```bash
cd 5gm-data
python db_to_numpy.py
```

## Stage 4: Running the code of a machine learning application
OUTDATED, more info on ML with @1176325.
To train an example classifier clone and run [vn-mimo-dnn](https://gitlab.lasse.ufpa.br/software/python-machine-learning/vn-mimo-dnn).

```bash
git clone https://gitlab.lasse.ufpa.br/software/python-machine-learning/vn-mimo-dnn
# just and example of parsing the TFRecrod file
PYTHONPATH=$(pwd):$PYTHONPATH python vn-mimo-dnn/inputprocessing.py
# train the classifier
PYTHONPATH=$(pwd):$PYTHONPATH python vn-mimo-dnn/classifier.py
```

# Database files already available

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

# Cheatsheet

## Update all projects

```bash
cd 5gm-rwi-simulation/
git pull
python setup.py install
pip install --upgrade git+https://gitlab.lasse.ufpa.br/software/python-machine-learning/rwi-parsing@master#egg=rwiparsing
pip install --upgrade git+https://gitlab.lasse.ufpa.br/software/python-machine-learning/rwi-3d-modeling@master#egg=rwimodeling
```

## See installed packages

When installing 5gm-data, mandatory dependencies are automatically installed in your system. To see them, one can type `pip freeze`. To see where they were installed: `pip show`.

```bash
$ pip show rwiparsing
Name: rwiparsing
Version: 1.0
Summary: Parsing of Remcom Wireless InSite .p2m files
Home-page: https://gitlab.lasse.ufpa.br/software/python-machine-learning/rwi-parsing
Author: LASSE
Author-email: pedosb@gmail.com
License: UNKNOWN
Location: /Users/psb/.virtualenvs/intellij/lib/python3.6/site-packages
Requires:
```

## Modify code or update an "automatically" installed dependencies

The suggestion is that you do not directly edit a dependency file.
As an example, 5gm-rwi-parsing was automatically installed. If you want to modify it, instead of finding the file in your dependencies folder and modifying it, you should obtain the specific project source code from Github (clone 5gm-rwi-parsing, which is different than installing it as a dependency), modify it and then install the new version.

```bash
git clone https://gitlab.lasse.ufpa.br/software/python-machine-learning/rwi-parsing
# do your changes and then install with your modifications
cd rwi-parsing
python setup.py install
```

Hint from Pedro: 
Sometimes if I think that a file/package is not being overwritten I remove it and then install it again. To uninstall I use `pip show` to see where it is installed "Location:" and remove the folder.

## See from where a Python module is being imported

```python
import rwiparsing
inspect.getsourcefile(rwiparsing)
```