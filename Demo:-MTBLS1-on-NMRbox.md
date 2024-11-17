## What this accomplishes

This demo is meant to get you up and running with SAFER (Spectral Annotation by Feature Extraction and Recovery) on NMRbox so you can annotate your studies on Metabolights, but a few quick steps will allow you to run just about any standard 1H1D dataset with > ~ 10 samples. It takes you from a basic spectral matrix, through parameter file and NMRBox environment setup, running the R pipeline, and browsing the results. 

At the end, you'll have: 
- a working parameter file
- extracted and quantified, statistically supported features
- predicted locations of the features in both reference and dataset spectra

_Thanks to Chris Esselman of Art Edison's Lab at University of Georgia for helping us get this running on NMRbox! We are continuously developing SAFER, and appreciate your patience and reporting should you encounter bugs or want to suggest features. Collabs are welcome._

## Prepare your data

The data we'll be using is from Salek et al. (2007) which compares human urine (Type 2 Diabetes vs. control, male and female). 
It is available under study name MTBLS1 [here](https://www.ebi.ac.uk/metabolights/editor/MTBLS1/descriptors). However, we have processed the data for use in SAFER. There were several data types submitted for this study; we will use [noesypr1d 1r files](https://ftp.ebi.ac.uk/pub/databases/metabolights/studies/mariana/spectral_matrices/MTBLS1_1r_noesypr1d_spectralMatrix.RDS) (i.e. processed in Topspin). It has  ~130 spectra, plenty of pH-induced peak shifting, and some overlapped regions as well. Additionally, it has author-submitted annotations that we can check later. 

## Get your reference library file

SAFER requires a specifically formatted reference library file. (Note: it is simple to make for any spectra, but beyond the scope here). We'll use the GISSMO 700 MHz simulated database slice, [data.list_700MHz_mtbls1_annots.RDS](https://ftp.ebi.ac.uk/pub/databases/metabolights/studies/mariana/gissmo_ref/data.list_700MHz_mtbls1_annots.RDS) for this run, since MTBLS1 was collected at ~700 MHz. 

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

Opening terminal from your home screen, and running the command 

```mkdir -p Documents/safer/{results,params,matrices,libraries}```

will accomplish this.

This makes it easy to loop through results, params, etc., and so my input files can easily be reused. However, there is a lot of flexibility in where things come from/go depending on how you set up the paths in your parameters file (see below or [here](https://github.com/EBI-Metabolights/SAFERnmr/wiki/Parameters-File-description)).

## Add your data so it's accessible

Upload/transfer the files above into the following locations on your NMRbox workspace:
data.list_700MHz_mtbls1_annots.RDS -> username/Documents/safer/libraries
MTBLS1_1r_noesypr1d_spectralMatrix.RDS -> username/Documents/safer/matrices

<details>
<summary>Using VNC Viewer file transfer</summary>
<img width="913" alt="image" src="https://github.com/user-attachments/assets/4634a42b-eaeb-43ca-a6ce-1efea528710b">
<img width="661" alt="image" src="https://github.com/user-attachments/assets/e46d33d7-cc40-41c6-84f9-51382e062a1e">

Click "Send files...". A file selector window will open on your machine. Select the file to upload, hit Enter. Then the following will show up on NMRBox: 
<img width="562" alt="image" src="https://github.com/user-attachments/assets/cae363fd-16c0-4c69-b233-517dcb7bed44">

Note the "Fetch files to..." field in the window. You can change this. Currently, it's going to the active file browser folder on Box. 

<img width="780" alt="image" src="https://github.com/user-attachments/assets/94616ccf-3e0d-4a8c-a164-6cbdd934c2ba">

Move to ./matrices. 

</details>

## Prepare your parameters file

For this run, paste the following into a text file called params_saferDemo.yaml:

<details>
<summary>params_saferDemo.yaml</summary>
<blockquote>

```

dirs:
  temp: /home/nmrbox/mjudge/Documents/safer/results
study:
  id: MTBLS1
  spectrometer.frequency: 700.0
files:
  spectral.matrix: /home/nmrbox/mjudge/Documents/safer/matrices/MTBLS1_1r_noesypr1d_spectralMatrix.RDS
  lib.data: /home/nmrbox/mjudge/Documents/safer/libraries/data.list_700MHz_mtbls1_annots.RDS
corrpockets:
  half.window: 0.06
  noise.percentile: 0.99
  only.region.between: ~
  rcutoff: 0.7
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
    filtered.out: no
    filtered.features: no
    cleaned.clusters: no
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

<details>
<summary>Key Parameters to Pay Attention To</summary>
<blockquote>

#### Filepaths
- `dirs`:
  - `temp`:  
    This is where the results file will be written to for this run. The results will be in an automatically named directory in the provided location.
  
- `files`:
  - `spectral.matrix`:  
    This is your MTBLS1 data file.
  - `lib.data`:  
    This is your GISSMO library file.

#### Other Parameters
- `storm: correlation.r.cutoff`: 
  0.8 is usually okay. Avoid going lower than 0.7.
  
- `matching`:
  - `r.thresh`:  
    0.8 is usually okay. Avoid going lower than 0.7.
  - `filtering:`
    - `ppm.tol`:  
      PPM tolerance for matches; 0.1 ppm = +/- 0.1 ppm.
    - `max.backfits`:  
      Raising this gives better results, but requires more compute. Keep this around 10^5 - 10^7 for starters.

- `par: ncores` 
  This is the number of CPUs to parallelize across. On NMRbox, 16 is usually okay. If you have more compute, you can increase the number for roughly linear time savings, but RAM demands will increase as well.

- `opts: npoints` 
  This is the number of points to interpolate the data to. Some datasets have way more spectral points than needed, like 64k or 128k. 32k is usually enough, and reducing this results in big time savings. Going below 16k is not recommended.


</details>

> [More info on parameters](https://github.com/EBI-Metabolights/SAFERnmr/wiki/Parameters-File-description)

Make sure you change `username` to your actual username. You can either create this file on NMRbox, or make locally and add to NMRbox:
params_saferDemo.yaml -> username/Documents/safer/params


*Check to make sure the filepaths in your params file on NMRbox actually correspond to the directories things will be read from/written to! A good practice is to always copy the paths directly from the file browser or terminal to avoid typos etc.*

## Clone the Github onto NMRbox

In the top left corner, click this icon:

<img width="145" alt="image" src="https://github.com/user-attachments/assets/aa0701b0-30d6-4c79-a3b5-9aa0dd7708cb">

Search for Github Desktop:

<img width="415" alt="image" src="https://github.com/user-attachments/assets/50067ea8-11cd-4d65-8002-277c1b208021">

>> Note: if prompted for a keyring, just hit 'Cancel'. Github will still open. 
</details>

<details>
<summary>image</summary>
<blockquote>

<img width="630" alt="image" src="https://github.com/user-attachments/assets/3cac8583-b0e2-41d4-a985-6787166726c9">

</details>


Follow the steps [here](https://github.com/EBI-Metabolights/SAFERnmr/wiki/Cloning-Github-repository#the-safer-way)

Record the path to your clone of the github repo on NMRbox.

## Build the singularity image from the available Docker image

We maintain a [Docker Image](https://hub.docker.com/r/mtbls/safer) from which a Singularity Image is built on your workspace (it will remain there, so only need to run the first time, or when updating):

Open the Terminal Emulator in your NMRbox workspace (home folder).

Type: 
```
singularity pull docker://mtbls/safer-nmr:latest
```
Next, open an R session in the terminal:

```
singularity exec safer-nmr_latest.sif R
```
You should see something like this: 
<img width="818" alt="image" src="https://github.com/user-attachments/assets/b4e3e60b-2d96-450d-8e98-db5620cc1c23">

Load the R package in the R session. Recall your Github clone path from above and replace 'path/to/local/safer/repo' with that. Run the command in the terminal - this makes all the SAFER functions available:

```
library(SAFERnmr)
```
<details>
<summary>Using a current branch directly from Github:</summary>
<blockquote>

If you want to use the most current version of the repository on any branch (instead of using the Docker version), you can do so by calling 
`devtools::document('path/to/local/safer/repo')` instead of `library(SAFERnmr)`

</details>

<details>
<summary>It is normal to see a couple warnings at this point.</summary>
<blockquote>

<img width="802" alt="image" src="https://github.com/user-attachments/assets/01d61d1d-7402-4333-b6e4-1ab2c77813bd"> 

</details>

## Run the pipeline
Almost done! Run the pipeline command (assuming your parameter file is set up and saved!):
```
pipeline(params_loc = '/home/nmrbox/username/Documents/safer/params/params_saferDemo.yaml')

```

## Looking at the results:

Visualize your results on the NMRbox browser or download the results directory, unzip, start the R session, rebuild the package, and run locally.):

```
browse_evidence('path_data_directory')
```

<img width="786" alt="image" src="https://github.com/user-attachments/assets/fd335613-0ab1-4ea3-9ba7-65d97aee4ee1">

You will see an address reported in the terminal. Highlight, right click, and select "Open Link" (you won't have to do this if running locally).

<img width="280" alt="image" src="https://github.com/user-attachments/assets/e854e3e8-1a09-4927-8ff2-6c6be518603d">

You should see the results viewer like this:

<img width="1215" alt="image" src="https://github.com/user-attachments/assets/72421aa5-d194-4374-93bd-b43455193778">

To get better resolution, you can click the icon in the upper left corner and type to search 'Resolution Changer', and select:

<img width="562" alt="image" src="https://github.com/user-attachments/assets/6eb41641-fd4c-4501-b9a7-c0fe51b36060">

The dimensions can then be increased:

<img width="329" alt="image" src="https://github.com/user-attachments/assets/8993c306-9176-4c25-aab7-70a503a1815c">

Search for your metabolite of interest (click the , or browse the heatmap to see high-scoring metabolites. The heatmap shows the score for each metabolite (rows) in each sample (columns). Clicking a point on the heatmap selects that metabolite. 
> Note: Click and drag to draw a box for zooming/selecting. If you click and drag directly horizontal, only the horizontal axis will be zoomed. Same for the vertical axis. A tutorial on zooming/selecting on a plotly chart can be found [here](https://plotly.com/chart-studio-help/zoom-pan-hover-controls/). 

Once a metabolite is selected from the search bar or heatmap, the metabolite reference spectrum will be displayed in the left upper left panel, and the sample-specific scores will be plotted in the lower right panel. First, horizontal zoom to include all reference peaks (or peaks of interest. Then use the selection box to select the peaks. Next, in the scores plot, use the selection tool to select one or more high-scoring samples. The default is to display in the lower left panel the positions on the reference spectrum where features matched. There are buttons to toggle between the two currently available plot types: Features on Reference (shows the alignment of features to the reference region being displayed), and Ref-Features on Samples (shows the matched reference regions, fit to your dataset spectra).

To download the data, I find it easiest to right click the dataset in your results directory, select Create Archive (to zip the directory), then use the following rsync command to update a local directory on your machine to match the zip files on the NMRbox directory. 

```
rsync -avz --progress --include '*/' --include '*.zip' --exclude './*' <username@element.nmrbox.org:~/Documents/safer/results/> <mymachine/.../pipeline_runs_new>
```

> Note: Remove the <> and replace with your directories. In "username@element.nmrbox.org", replace 'username' with your username and 'element' with one of the available VMs on NMRbox (e.g. 'helium'). You will be prompted for your NMRbox password to grant rsync access to your directory. 

