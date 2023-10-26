## What the parameter file does:

The parameter file stores your parameter settings and passes them in a systematic format (yaml) to the pipeline for use by all the different functions. It also lets us index all the SAFER runs we've done by their parameter sets. The names of the parameters should match SAFER parameter names exactly, and the inputs are interpreted and checked by the valid_pars() function, which, in some cases, might modify a parameter if needed for formatting. Warnings are printed to the log/terminal if the function detects any parameter values out of the ordinary, and will attempt to assign basic params if possible and not present.

## You'll need the following fields in a .yaml file: 
_Note: yaml format has some requirements:_
* alpha characters followed by colon indicate a heading
* each space following a newline indicates nesting (or a sub-heading)
* alpha characters followed by colon and non-whitespace characters indicate name-value pairs 
* the file should end in a newline (no spaces)
* two or more elements can be passed to a single param and interpreted as a vector, see e.g. tina: bounds
* you can check if a file is yaml-formatted by reading it into R with yaml::yaml.load_file(). I find it useful to have an LLM like ChatGPT check them for me as well. 

<details>
<summary>dirs:</summary>

* temp: /Users/mjudge/Documents/SAFERstuff/safer_runs/MTBLS395_1r_cpmgpr1d.comp_spectralMatrix.RDS
* lib: /Users/mjudge/Documents/SAFERstuff/library_files

</details>

<details>
<summary>study:</summary>

* id: MTBLS395
* spectrometer.frequency: 600.0

</details>

<details>
<summary>files:</summary>

* spectral.matrix: /Users/mjudge/Documents/SAFERstuff/spectral_matrices/MTBLS395_1r_cpmgpr1d.comp_spectralMatrix.RDS
* lib.data: /Users/mjudge/Documents/SAFERstuff/library_files/data.list_600MHz.RDS
  
</details>

<details>
<summary>corrpockets:</summary>

* half.window: 0.06
* noise.percentile: 0.99
* only.region.between: ~
* rcutoff: 0.5

</details>

<details>
<summary>storm:</summary>

* correlation.r.cutoff: 0.8
* q: 0.01
* b: 1.5
* number.of.plots: 250
  
</details>

<details>
<summary>tina:</summary>

* bounds:
* * - -1.0
* * - 11.0
* min.subset: 5.0
* prom.ratio: 0.3
* do.clustering: no
* clustering:
	max.eps: 50
	minPts: 2
	eps.stepsize: 0.01
 <details>
 <summary>    plots:</summary>
 
  * max.plots: 600
  * filtered.out: yes
  * filtered.features: yes
  * cleaned.clusters: yes
	
 </details>
 
</details>

<details>
<summary>matching:</summary>

* cluster.profile: representative.feature
* ref.sig.SD.cutoff: 0.01
* max.hits: 5
* r.thresh: 0.8
* p.thresh: 0.01
* filtering:
	res.area.threshold: 0.25
	ppm.tol: 0.1
	max.backfits: 5.0e+07
	select: random
    
</details>
    
<details>
<summary>par:</summary>


* ncores: 48.0
* type: FORK
    
</details>
    
  
<details>
<summary>galaxy:</summary>

* enabled: no
    
</details>
    
  
<details>
<summary>debug:</summary>

* enabled: no
* throttle_features: 100
* all.outputs: yes

</details>
    
