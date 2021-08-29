# Tejaas Installation Guide

If you encounter a problem during the installation procedure, please see the Troubleshooting Installation section in the FAQ for a possible solution.

## Quick start

Tejaas is distributed via [pypi](https://pypi.python.org/pypi/tejaas). The simplest way to install a Python module from pypi is with `pip`:
```
pip install tejaas
```
but the work environment requires installing several components as discussed below.

## Overview of Tejaas dependencies

To install Tejaas, you will need to have the following software on your computer:

1. [Python](http://python.org/) (version 3.6 or greater).
2. Intel MKL library
3. any flavor of MPI linked to the Intel MKL library (e.g. OpenMPI)
4. Several Python modules, namely
  - [NumPy](http://www.numpy.org/) / array operations
  - [SciPy](https://www.scipy.org/) / optimization and other special functions
  - [statsmodel](http://www.statsmodels.org/stable/index.html) / used for ECDF calculation in JPA-score
  - [Pygtrie](https://pypi.org/project/pygtrie/) / used for reading MAF file in RR-score / maf null
  - [mpi4py](https://mpi4py.readthedocs.io/en/stable/) / linked to MPI and MKL for python parallelization
  - [scikit-learn](https://scikit-learn.org/stable/index.html) / used for PCA decomposition in KNN correction

Installing Tejaas requires setting up your computing environment to ensure that these components can communicate with each other. We will explain how to do this in the steps below.

## 1. Install python >= 3.6

To use Tejaas, you must have Python version 3.6 or greater. There are several ways you can install Python >= 3.6.

**Our recommendation:** Install Python via a [conda](https://conda.io/docs)-based package manager such as [Miniconda](https://conda.io/miniconda.html) or [Anaconda](https://anaconda.org/). If you are starting from scratch, we recommend [Miniconda](https://conda.io/miniconda.html) and follow the [installation instructions](https://conda.io/projects/conda/en/latest/user-guide/install/index.html).

Once Miniconda is installed, you can create a Python environment using:
```
conda create -n py39 python=3.9
conda activate py39
```

**Other options:** Tejaas will also work with standalone distributions of Python (e.g., downloaded from [Python.org](https://www.python.org/)), and the instructions below should work regardless of how Python is installed on your computer. 

## 2. Check your Python installation

Tejaas is distributed via [pypi](https://pypi.python.org/pypi/tejaas). The simplest way to install a Python module from pypi is with `pip`. [All recent Python versions are by default bundled with pip](https://pip.pypa.io/en/stable/installing). Before running `pip`, check that you are running the version bundled with Python >= 3.6:
```
python --version
pip --version
```
If the reported Python version is or greater than 3.6.0 and `pip` is reported to come from that version (eg. `pip 9.0.1 from /path/to/python (python 3.6)`), then you are ready for the next step.

**Important:** *In the instructions below, we assume your Python 3.6+ executable is `python`, and your pip (python 3.6+) executable is `pip`. However, you might need to replace `python` with `python3` and `pip` with `pip3`.*

If you already have an old version of Miniconda or Anaconda installed, but you do not have Python >= 3.6, see [here](https://github.com/soedinglab/tejaas/wiki/faq#installation-troubleshoot) for advice on how to proceed.

## 3. MPI interface
Tejaas uses MPI interface for parallel computation. If you are trying out Tejaas in your local computer, you can install [OpenMPI]() following the [build instructions](https://www.open-mpi.org/faq/?category=building). OpenMPI is generally provided in most remote servers. The command to load the module will be different on different systems. For example, at the GWDG server at MPIBPC, it can be loaded using
```
module load openmpi
```
Please contact the system administrator if you are having trouble using OpenMPI.

## 3. Install dependencies

We activate the newly created environment, and install the required dependencies
```
conda activate py39
conda install numpy scipy scikit-learn statsmodels
```
The functions in `numpy` and `scipy` requires linear algebra routines. By default, MKL is installed by `conda`. If you want to use OpenBLAS for the linear algebra routines, you can use `conda install "libblas=*=*openblas" numpy scipy scikit-learn statsmodels`, but it is not recommended.
**Tejaas will automatically use whichever linear algebra routine is used by `numpy`**.

Pygtrie is not provided by Miniconda and has to be installed using `pip`:
```
pip install pygtrie
```

We recommend installing the latest `mpi4py` package from `conda-forge` repository:
```
conda install -c conda-forge mpi4py
```
Some users have reported problems using the default `mpi4py` package from conda. 