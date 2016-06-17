Downloading the Code
====================
The code base is currently maintained in Subversion at NCAR and requires CESM developer's access to download. 
Eventually, all the code will be ported to Github and made available to the public. The trunk URL is:

    https://svn-ccsm-models.cgd.ucar.edu/postprocessing/trunk_tags

Users should download the most current trunk tag.

For example:

    svn co https://svn-ccsm-models.cgd.ucar.edu/postprocessing/trunk_tags/postprocessing_20160617 [POSTPROCESS_PATH]
    cd [POSTPROCESS_PATH]
    ./create_python_env -help

will return:

::

SYNOPSIS

     create_python_env [options]

     This script sets up the python virtual environment (env) for a given supported machine.
     This script executes the following steps:
     - loads the python modules for this machine necessary to boot-strap the env
     - make env
     - activate env
     - install post-processing tools into the env
     - compile/install additional tools (e.g. zonal_average tool for ocn diag)
     - run unittests
     - deactivate env

OPTIONS

     -cimeroot       specify the CESM / CIME root directory
     -machine        specify a CESM supported machine name.
     -help           Print this help message and exit
