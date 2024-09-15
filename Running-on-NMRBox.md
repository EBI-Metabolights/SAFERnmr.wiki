## Running on [NMRBox](https://nmrbox.nmrhub.org/)

We have had good success running SAFER on NMRBox, and recommend trying that as well. The latest docker/singularity images can be built with:
We maintain a [Docker Image](https://hub.docker.com/r/mtbls/safer) from which a Singularity Image is built on your workspace (it will remain there, so only need to run the first time, or when updating):

```
singularity pull docker://mtbls/safer
```
Next, open an R session in the terminal:

```
singularity exec safer_latest.sif R
```
Build the R package in the R session. This makes all the SAFER functions available:
```
devtools::document('path/to/local/safer/repo')
```
Finally, run the pipeline command (assuming your parameter file is set up and saved!):
```
pipeline(params_loc = '…/param_template.yaml')
```
And visualize your results on the NMRbox browser or download the results directory, unzip, start the R session, rebuild the package, and run locally.):
```
browse_evidence('path_data_directory')
```

***
If you are getting stuck running SAFER on NMRBox then feel free to raise an issue here on github, open a discussion here on github or email me directly at cmartin@ebi.ac.uk
***