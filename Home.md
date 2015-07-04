Welcome to the CarbonAllocation_CMIP5 wiki!

Just a collection of scripts to explore and analyze CMIP5 output. 

You will need the following R packages:
* install.packages('RCMIP5')
* install.packages('ncdf')
* install.packages('raster')
* install.packages('rgeos')
* install.packages('rgdal')
* install.packages('sp')

Store the data in a file structure as follows:
* /recal
* /recal/MODELNAME
* /recal/MODELNAME/
* /recal/MODELNAME/RUN

for example:
/R_project_home/recal/CESM1-BGC/historical