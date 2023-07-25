How to answer the interactive dialog boxes from MAIN-write_dmqc.m ?

Example for a 2000m core float: 

_Cycles 1-50:  the salinity is good and does not need any correction_

_Cycles 51-165:  the salinity is not adjustable  and PSAL_ADJUSTED_QC=4_

1. Correction to apply ? => answer **NO CORRECTION**

![image](https://github.com/euroargodev/dm_floats/assets/38859979/d466beaa-4c0b-4e22-8bc9-008717be7d22)

2. SET ADJUSTED_QC   => answer **CHANGE** 

![image](https://github.com/euroargodev/dm_floats/assets/38859979/255a816f-4756-44bd-92e8-d801523eb972)

 and set PSAL_ADJUSTED_QC=4 for cycle 51-165

![image](https://github.com/euroargodev/dm_floats/assets/38859979/fdc8c9c3-e8b2-482e-8186-1c31fd9d1917)

CHANGE DEFAULT PSAL_ADJUSTED_QC FOR OTHER CYCLES ? => answer **NO**

![image](https://github.com/euroargodev/dm_floats/assets/38859979/496c09aa-ea2e-4162-b3e3-89b3c7af189c)

![image](https://github.com/euroargodev/dm_floats/assets/38859979/2949af6d-5dd4-4a8f-aba5-00f74d70eed4)

![image](https://github.com/euroargodev/dm_floats/assets/38859979/c8697ecd-dc27-4069-8878-1a69a7b3772b)

 How do you want to store calibration information => answer ** N_CALIB=1

![image](https://github.com/euroargodev/dm_floats/assets/38859979/24957999-d246-4d71-88fd-265872f44a40)

If the salinity is not corrected for thermal mass effect (e.g by applying Greg Jonhson's routine) => answer **NO** 

![image](https://github.com/euroargodev/dm_floats/assets/38859979/15776c06-b385-4237-808c-04d2b4cdb689)


