## Prerequisites
-  NCEPLIBS and third party libraries need to be installed on the new platform
-  An example can be seen [here](https://github.com/ufs-community/ufs-s2s-model/pull/213/files#diff-d5a6f6c488061ae89c0bc5bf95df88ad)
 
## Files to be changed/added
### S2S
- `modulefiles/<machine>.<compiler>/fv3`
- `conf/configure.fv3.<machine>.<compiler>`
- `tests/compile.sh`, if necessary
- An example can be seen [here](https://github.com/ufs-community/ufs-s2s-model/pull/213/files) for `stampede.intel`
- To compile, `cd tests` followed by `./compile.sh ../FV3 stampede.intel 'MAKE_OPT'`, see [here for details](https://github.com/ufs-community/ufs-s2s-model/wiki/Building-UFS-S2S-model-using-compile.sh-script)

### MOM6 (mkmf)
- `MOM6-interface/mkmf/templates/<machine>-<compiler>.mk`
- An example can be seen [here](https://github.com/NOAA-EMC/mkmf/pull/10/files) for `stampede-intel`

### CICE
- `CICE-interface/CICE/configuration/scripts/forapps/ufs/comp_ice.backend.clean`
- `CICE-interface/CICE/configuration/scripts/forapps/ufs/comp_ice.backend.libcice`
- `CICE-interface/CICE/configuration/scripts/machines/Macros.<machine>_<compiler>`
- An example can be seen [here](https://github.com/NOAA-EMC/CICE/pull/19/files) for `stampede_intel`

### WW3
- `WW3/model/esmf/Makefile`
- `WW3/model/bin/w3_setup`
- `WW3/model/bin/cmplr.env`
- An example can be seen [here](https://github.com/NOAA-EMC/WW3/pull/256/files) for `stampede`