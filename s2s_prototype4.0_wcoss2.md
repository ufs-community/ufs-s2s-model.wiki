This tag was created on 5/22/2020.

This tag contains code changes to run s2s_prototype4.0 on wcoss phase2 machine.

For the detailed code updates in s2s_prototype4.0, please check:

[s2s_prototype4.0](https://github.com/ufs-community/ufs-s2s-model/wiki/s2s_prototype4.0)

Additional Changes include in this tags are:

1) Add CCPP configuration in conf/configure.fv3_coupled.wcoss_phase2
2) Update wcoss phase 2 module files to use Intel 18.0.1.163 compiler and updated nceplibs.
3) In fv3atm, remove " -xCORE-AVX2" in ccpp/CMakeLists.txt; add wcoss_phase2 to support platforms in ccpp/build_ccpp.sh and ccpp/set_compilers.sh; and remove rstrip in stdout and stderr in ccpp/framework/scripts/common.py  