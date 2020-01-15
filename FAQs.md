## Frequently Asked Questions
 
### Turning off ESMF PET logs
In parm/model_configure.IN, ESMF PET logs are turned on automatically. To turn off ESMF PET logs, change
```
print_esmf: .true.
```
to
```
print_esmf: .false.
```
### Creating instantaneous CICE5 history files

By default, the CICE5 history files are 6 hourly means. For comparison to FV3 output, it is often helpful to have CICE5 history files as instantaneous 6 hour snapshots. To turn off averaging in the CICE5 output, set
```
 CICE_HIST_AVG='.false.'
```
in the appropriate compset test.
