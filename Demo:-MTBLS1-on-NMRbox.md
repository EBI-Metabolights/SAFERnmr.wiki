## Prepare your data

The data we'll be using is from Salek et al. (2007) which compares human urine (Type 2 Diabetes vs. control, male and female). 
It is available under study name MTBLS1 [here](https://www.ebi.ac.uk/metabolights/editor/MTBLS1/descriptors). However, we have processed the data for use in SAFER. There were several data types submitted for this study; we will use [noesypr1d 1r files](https://ftp.ebi.ac.uk/pub/databases/metabolights/studies/mariana/spectral_matrices/MTBLS1_1r_noesypr1d_spectralMatrix.RDS) (i.e. processed in Topspin). 

## Get your reference library file

SAFER requires a specifically formatted reference library file. (Note: it is simple to make for any spectra, but beyond the scope here). We'll use the GISSMO 700 MHz simulated database slice, [data.list_700MHz.RDS] (https://ftp.ebi.ac.uk/pub/databases/metabolights/studies/mariana/gissmo_ref/data.list_700MHz.RDS) for this run, since MTBLS1 was collected at ~700 MHz. 

## Set up your directories in NMRbox:

I like to use the following structure in my workspace:

Suppose your user name on NMRbox is *username*

Make the following folders
```
/home
└── nmrbox
    └── username
        └── Documents
            └── safer
                ├── results
                ├── params
                ├── matrices
                └── libraries
```

This makes it easy to loop through results, params, etc., and so my input files can easily be reused. However, there is a lot of flexibility in where things come from/go depending on how you set up the paths in your parameters file (see below or [here](https://github.com/EBI-Metabolights/SAFERnmr/wiki/Parameters-File-description)).

## Add your data so it's accessible

Upload/transfer the files above into the following locations on your NMRbox workspace:
data.list_700MHz.RDS -> username/Documents/safer/libraries
MTBLS1_1r_noesypr1d_spectralMatrix.RDS -> username/Documents/safer/matrices

## Prepare your parameters file

For this run, paste the following into a text file called params_saferDemo.yaml:
<details>
<summary>params_saferDemo.yaml</summary>
<blockquote>

```

dirs:
  temp: /home/nmrbox/username/Documents/safer/results
study:
  id: MTBLS1
  spectrometer.frequency: 700.0
files:
  spectral.matrix: /home/nmrbox/username/Documents/safer/matrices/MTBLS1_1r_noesypr1d_spectralMatrix.RDS
  lib.data: /home/nmrbox/username/Documents/safer/libraries/data.list_700MHz.RDS
corrpockets:
  half.window: 0.06
  noise.percentile: 0.99
  only.region.between: ~
  rcutoff: 0.5
storm:
  correlation.r.cutoff: 0.8
  q: 0.01
  b: 1.5
  number.of.plots: 250
tina:
  bounds:
  - -1.0
  - 11.0
  min.subset: 5.0
  prom.ratio: 0.3
  do.clustering: no
  clustering:
    max.eps: 50
    minPts: 2
    eps.stepsize: 0.01
  nfeats: 10000
  plots:
    max.plots: 600
    filtered.out: yes
    filtered.features: yes
    cleaned.clusters: yes
matching:
  cluster.profile: representative.feature
  ref.sig.SD.cutoff: 0.01
  max.hits: 5
  r.thresh: 0.8
  p.thresh: 0.01
  filtering:
    res.area.threshold: 0.25
    ppm.tol: 0.1
    max.backfits: 1E7
par:
  ncores: 16
  type: FORK
galaxy:
  enabled: no
opts:
  npoints: 32000
debug:
  enabled: no
  throttle_features: 100
  all.outputs: yes

``` 
</details>


params_saferDemo.yaml