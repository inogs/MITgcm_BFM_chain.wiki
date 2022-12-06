# Introduction
MITgcm_BFM_chain is the overarching algorithm of the high-resolution, relocatable modeling system for short-term forecasts developed in the framework of the SHAREMED (MED Programme) strategic project. The code has been implemented during the project and capitalizes on the OGS ECHO group experience in hydrodynamic-biogeochemical modeling and operational oceanography.<br />
The relocatable system is based on the coupled hydrodynamic-biogeochemical model MITgcm-BFM, and it is initialized and forced by the Copernicus Marine Environment Monitoring Service (CMEMS-CMS) and other available operational products (e.g., satellite data, in-situ measurements). The forecasting system was designed to be easily relocatable: it was firstly implemented in operational mode in the northern Adriatic study site, then it was further tested and applied in a cluster of transnational coastal areas in the Mediterranean Sea (i.e., Sicily Channel -WP4.5- and North Western Med and sub-basins -WP5.1-). All the local implementations were customized by adapting the python and bash scripts developed for the pre- and post-processing phases of each operational system, which shapes up to be an effective regional downscaling of the Copernicus Marine Service (CMS) Analysis and Forecast products.
MITgcm_BFM_chain has been designed for expert users, with a suite of scripts and procedures for downloading initial, boundary and forcing data and for model set up, once the user has selected a specific geographical domain. This documentation provides the basic instructions to customize and apply the MITgcm-BFM model to different areas of the Mediterranean Sea.

# General description of the relocatable forecasting system
The relocatable forecasting system was developed by OGS and it is built upon the coupled hydrodynamic-biogeochemical model based on the MITgcm and BFM open-source codes (Figure 1), both of which keep up to the state-of-the-art in the scope of ocean modeling. It is nested into the CMEMS Analysis and Forecasting system, and it includes the whole operational chain for running the simulations on a daily basis.<br />
The general documentation for the coupled (hydrodynamic-biogeochemical) model MITgcm-BFM can be found at the following links:
* hydrodynamic model: http://mitgcm.org
* biogeochemical model: https://cmcc-foundation.github.io/ - www.bfm-community.eu/
* coupler (MITgcm-BFM): https://gmd.copernicus.org/articles/10/1423/2017/

The “relocability” means that an experienced user should be able to implement and run the forecasting system on his/her own HPC platform without too many efforts. Indeed, the operational chain includes pre-processing, launch and post-processing steps, i.e.:
* selection, “cut” and interpolation of the initial (ICs) and open boundary conditions (OBCs) from CMEMS;
* integration of river contributions into the open boundary condition (OBCs: sections/”slices” derived from CMEMS);
* definition of surface and bottom biogeochemical fluxes;
* creation of model namelists containing all the runtime parameters;
* various scripts in order to manipulate meteorological forcings originating from different sources/services.
<img width="1799" alt="MITgcm_BFM" src="https://user-images.githubusercontent.com/48959301/205993667-269e750e-5982-4ff6-a49c-7a7243b632f1.png">
Figure 1 - Description of the MITgcm-BFM coupling used in SHAREMED.
<br />
<br />
The forecasting system was initially developed by OGS on the northern Adriatic Sea (at 1/128° resolution) and it is running operationally since several years, providing 72-hour forecasts (http://medeaf.ogs.it/adriatic). The implementation of the relocatable system relies on code sharing through GitHub repositories and, during the project, different customized configurations were developed at each study site (Figure 2).
<br />
<br />
<img width="1708" alt="SHAREMED_relocatable_system_logos_wiki_cut" src="https://user-images.githubusercontent.com/48959301/205995242-30b0f491-ad34-4d7e-bbcf-bfaba47cad76.png">
<br />
<br />
Figure 2 - The different configurations of the relocatable forecasting system in SHAREMED. 

# Instructions to compile and build the coupled MITgcm-BFM executable
In order to build the MITgcm-BFM executable, the user must follow the steps below.<br />
Define your `ModelBuild` directory and clone from the GitHub repository the tool for building the model:<br />
`DIR=ModelBuild`<br />
`git clone git@github.com:inogs/MITgcmBFM-build.git $DIR`<br />
Download the source code of **BFM**, of the **coupler** and of **MITgcm**:<br />
`cd $DIR`<br />
`git checkout main`<br />
`./downloader_MITgcm_bfm.sh`<br />
Edit `builder_MITgcm_bfm.sh`, to set debug mode or not, compiler, modules, etc…<br />
For example:<br />
`MIT_COMPILER=intel (gfortran)`<br />
`export MODULEFILE=$PWD/compilers/machine_modules/g100.intel` (`fluxus.gfortran`, `yourmachine.yourcompiler`)<br />
Put your HPC-platform-specific _INC_FILE_ for BFM in:<br />
`$BFMDIR/compilers/$INC_FILE` (e.g., `x86_64.LINUX.gfortran.inc`)<br />
Compile and build BFM:<br />
`./builder_MITgcm_bfm.sh -o bfm`<br />
Decide the number of cores and the domain decomposition of your model run, configuring your `SIZE.h` (e.g., choosing among the various options of the northern Adriatic benchmark experiment). E.g., for 95 cores:<br />
`cp presets/NORTH_ADRIATIC/SIZE.h_095p presets/NORTH_ADRIATIC/SIZE.h`<br />
Configure/customize the setup:<br />
`./configure_MITgcm_bfm.sh`<br />
If needed, update the `MYCODE` directory with your own modified routines (different OBCs, meteorological forcing files, etc...).<br />
Put your HPC-platform-specific _INC_FILE_ for MITgcm in:<br />
`$PWD/compilers/$INC_FILE` (e.g., `x86_64.LINUX.gfortran.inc`).<br />
Compile and build MITgcm: use the same builder used for compiling BFM (i.e., `builder_MITgcm_bfm.sh`)<br />
`./builder_MITgcm_bfm.sh -o MITgcm`<br />
The executable (`mitgcmuv`) is in `$PWD/MITGCM_BUILD`.<br />
