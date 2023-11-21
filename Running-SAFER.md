# Steps for the SAFER annotation pipeline:

 1) Make sure you have gone through the [setup steps](https://github.com/EBI-Metabolights/SAFER/wiki/Setup)
 2) Pull the latest version of SAFER from the main branch.
 3) Open Terminal and type ‘R’, or open Rstudio (this will start R). 
 4) Build the package by typing 

    `devtools::document(‘../GitHub/SAFER')`

    _Note: change the filepath to your local clone of the repository_

    _Note: if warnings suggest running an `rm()` command on a function, execute those and repeat (1)_
    
You should see the following output:

 <img width="468" alt="image" src="https://github.com/EBI-Metabolights/SAFER/assets/15824301/2bf71cd9-0dd8-456b-8730-066ce98140c1">

 5) Open `param_template.yaml` or see [parameter file setup](https://github.com/EBI-Metabolights/SAFERnmr/wiki/Parameters-File-description)
- check to make sure `tmp.dir` is set to a location that exists or can be created (no nested folders). For example, you want to create a directory for this run in `…/Documents` called `current_run`. Set `tmp.dir` to `…/Documents/current_run`. 
	- check that the study parameters are correct
	- check the following are set to full filepaths on your machine:
		- `…/lib.info.RDS`
this file can be obtained from: http://ftp.ebi.ac.uk/pub/databases/metabolights/studies/mariana/gissmo_ref/gissmo_lib.info.RDS 
		- `…/lib.data.RDS`
this file should match your dataset spectrometer frequency as closely as possible, and can be pulled from our list of GISSMO slices here:
http://ftp.ebi.ac.uk/pub/databases/metabolights/studies/mariana/gissmo_ref/ 
		- `…/spectral.matrix.RDS`
Options for this include:
1) supply your own spectral matrix (see [specifications]())
2) pull from MetaboLights via a study page
3) use one of the pre-converted MTBLS study matrices: http://ftp.ebi.ac.uk/pub/databases/metabolights/studies/mariana/spectral_matrices/ 

- check the `corrpocket` params. 

_Note: If not enough features are found, try the following (in order):_
1) open up the `half.window` by 50% (from default `0.03` ppm to `~0.05` ppm)
2) raise the `noise.percentile` to ~ .99, or 
3) lower the `r.cutoff` to as little as ~ 0.6. 
If `half.window` is too small, peak pairs may be getting missed, but if it is opened too wide, computational demands increase and inter-peak relationships may be captured. In general, the maximum expected J-coupling observed in a multiplet should be a good starting place, and this parameter shouldn’t affect too much as this is just a seed for STORM. The `noise.percentile` may also be too low (too strict). This should be near the top of this graph (here, set to `0.95`):

<img width="139" alt="image" src="https://github.com/EBI-Metabolights/SAFER/assets/15824301/48ba8a7b-2a94-41da-bd38-148e6d5f55dd">

More on this in the [FSE description](https://github.com/EBI-Metabolights/SAFER/wiki/How-FSE-works). As a last effort, you could lower either r.cutoff for STORM if the dataset is inherently very misaligned. Note that this will decrease the specificity of features, however, as it is a STOCSY threshold. You may need more samples to get misaligned features. 

 6) Run the pipeline:

    `pipeline(params_loc = '…/param_template.yaml')`

    _Note: change the filepath to match the params.yaml file you modified above! This will be copied to the tmp.dir, so it can be anywhere on your machine._

You should see the pipeline log scripts begin to print, starting with the FSE module:

 <img width="324" alt="image" src="https://github.com/EBI-Metabolights/SAFER/assets/15824301/a42d7987-8a2a-4f17-80c9-870622a90cc6">

That’s it! For the average 250-spectrum x 130K points dataset, about 2-10K features will be generated. Expected runtime is ~ 1h on 50 cores.
