Installing NEMO requires three components: 

* NEMO
* XIOS
* FABM (if coupling)

NB. All components should be compiled on the nodes where the model is intended to run.

## Install XIOS 2.5

Following instructions here: https://github.com/CefasRepRes/xios-2.5

In brief, the following command is submitted to the relevant nodes, using run_make.sbatch:

./make_xios --job 8 --arch UEAADA_INTEL

## Install FABM

FABM can be sourced from the following repository: https://github.com/fabm-model/fabm/

From instructions provided [here](https://github.com/fabm-model/fabm/wiki/Building-and-installing), the key steps to follow are:

1. Create a build directory, e.g., $HOME/local/fabm

2. Run the compilation within the build directory, on the required nodes where NEMO will run.

This can be achieved with the script [make_fabm.sbatch](https://github.com/CefasRepRes/NEMO4.0-FABM/make_fabm.sbatch), which contains:

```
source <path-to-NEMO>/add_mod_ada_intel.sh
cmake <path-to-FABM-source> -DFABM_HOST=nemo
make
make install
```
This example installs in $HOME/local/fabm/nemo/, with `add_mod_ada_intel.sh` defining the modules and path to the NEMO source.

NB. The default FABM installation path is $HOME/local/fabm. To install in a different path, e.g., FABM_HOME (specified in add_mod_ada_intel.sh), then update the cmake command as follows:
```
cmake <path-to-FABM-source> -DCMAKE_INSTALL_PREFIX=<path-to-FABM-build> -DFABM_HOST=nemo
```

## Install NEMO 

The original [JMMP repository](https://github.com/JMMP-Group/CO_AMM7) was based on NEMO v4.0.2. However, for consistency with CO9 configurations, here we make use of NEMO v4.0.4. 

The core NEMO code can be extracted from the NEMO repository here: https://forge.ipsl.jussieu.fr/nemo/svn/NEMO/releases/r4.0/r4.0.4/

However, to ensure we are making use of any more recent developments within JMMP, we recommend using the v4.0.4 branch available though the Met Office repository (MOSRS). This can be extracted from [here](https://code.metoffice.gov.uk/svn/nemo/NEMO/branches/NERC/NEMO_4.0.4_CO9_package_tides/) as follows: 
```
svn co https://code.metoffice.gov.uk/svn/nemo/NEMO/branches/NERC/NEMO_4.0.4_CO9_package_tides/
```

NB. Access to the MOSRS requires authorisation from a Met Office partner. Therefore, for ease of distribution within Cefas, a separate copy can also be found [here](https://github.com/CefasRepRes/NEMO_4.0.4_CO9_package_tides). 

To compile on Ada, follow similar procedure that used for [NEMO4.0_FABM](https://github.com/CefasRepRes/NEMO4.0-FABM/wiki/Installation-with-intel-compilers#install-nemo-fabm): 

* create arch/UEA/arch-UEAADA_INTEL.fcm 
* create add_mod_ada_intel.sh 
    * ensure this contains the correct paths to installation locations. 

Once this is in place, compile on UEA HPC using:
```
sbatch make_nemo.sbatch
```

The required modules and paths to FABM, XIOS and NEMO are sourced from [add_mod_ada_intel.sh](https://github.com/CefasRepRes/NEMO4.0-FABM/add_mod_ada_intel.sh), and should be updated to match the relevant local installation paths.

Within here, three variables are also used: ARCH, CFG and REF.

**ARCH** defines the relevant HPC configurations in use, e.g. UEAADA_INTEL, however, CFG and REF define the NEMO configuration and will require updating for the run of interest (e.g., AMM12, AMM7 or AMM15).

For use of NEMO AMM7-CO9 on Ada, we recommend NEMO4.0.4 as the reference configuration of choice. 

Further details on AMM7 test cases and required forcing files can be found [here](). 

## Troubleshooting

Once above steps are complete, and move to running NEMO, there can be various sources of error. In no particular order, it is recommended that you check the following: 

* Failure to compile? 
  * Check that you have the correct modules loaded for the nodes of choice? 

* Failure to run? 
  * For errors appearing in NEMO, these will be found in the resulting `ocean.output` file. 
    * Do you have the necessary input files (and paths included)? 
    * Is there an error in the namelist (ref or cfg)? 
  * For errors in XIOS, these will appear in the runtime files (e.g., jobID.err)
    * Do you have all the required XIOS (xml) files? 
    * Is the variable requested in the file_def defined in the field_def file?  

* Failure during run? 
  * Is there a missing forcing file? 
  * Is there an instability within the model? 