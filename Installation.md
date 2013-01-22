Download NCTOOLBOX
==================

####Most users: (standard version)

[Download the nctoolbox zip file](http://code.google.com/p/nctoolbox)

Extract the downloaded zip file somewhere and Install NCTOOLBOX (see below)

####Risk takers: (development version)

[Download a recent zipfile of the dev branch](https://github.com/nctoolbox/nctoolbox/zipball/master)

Extract the downloaded zip file somewhere and Install NCTOOLBOX (see below), or if you want to make sure ensure you have the latest, bleeding edge code:

Clone the source code repository: 


    git clone https://github.com/nctoolbox/nctoolbox.git


After the first time you clone, you can update to the latest source by doing the following:

    git pull origin master


Now, Install NCTOOLBOX (see below)

####Install NCTOOLBOX

In Matlab, change to the nctoolbox directory. For example:

    cd ~/Documents/Matlab/nctoolbox


In Matlab, run the setup_nctoolbox function

    setup_nctoolbox


If you want nctoolbox to be available each time you start Matlab, edit startup.m:

    edit startup.m


and add these lines:
    
    addpath('c:/change-to-your-path/nctoolbox')
    setup_nctoolbox