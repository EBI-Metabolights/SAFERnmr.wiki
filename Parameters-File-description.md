<details>
<summary>dirs</summary>
<blockquote>
 <details>
 <summary>temp</summary>
 <blockquote>
  /Users/mjudge/Documents/ftp_ebi/pipeline_runs_new<br>
  <details>
  <summary>description</summary>
  <blockquote>
   Local temp directory, where the timestamped run directory will be created. If the last part of this path doesn't exist, it will be created.<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>lib</summary>
 <blockquote>
  /nfs/production/odonovan/nmr_staging/gissmo_ref<br>
  <details>
  <summary>description</summary>
  <blockquote>
   The local directory from where reference library files are stored.<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>description</summary>
 <blockquote>
  Top-level filepaths for the pipeline.<br>
 </blockquote>
 </details>
</blockquote>
</details>

<details>
<summary>study</summary>
<blockquote>
 <details>
 <summary>id</summary>
 <blockquote>
  MTBLS1<br>
  <details>
  <summary>description</summary>
  <blockquote>
   This is the study ID (e.g. Metabolights study ID).<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>spectrometer.frequency</summary>
 <blockquote>
  700<br>
  <details>
  <summary>description</summary>
  <blockquote>
   What spectrometer frequency were the spectra acquired at in MHz?<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>description</summary>
 <blockquote>
  These are details about the study being analyzed - necessary for indexing results, but not checked if running locally.<br>
 </blockquote>
 </details>
</blockquote>
</details>

<details>
<summary>files</summary>
<blockquote>
 <details>
 <summary>spectral.matrix</summary>
 <blockquote>
  /nfs/production/odonovan/nmr_staging/spectral_matrices/MTBLS1_1r_noesypr1d_spectralMatrix.RDS<br>
  <details>
  <summary>description</summary>
  <blockquote>
   Filepath to the .RDS spectral matrix file being used. On Galaxy, this can be uploaded or selected. See [specifications](https://github.com/EBI-Metabolights/SAFER-NMR/wiki/Data-processing)<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>lib.data</summary>
 <blockquote>
  /nfs/production/odonovan/nmr_staging/gissmo_ref/data.list_700MHz.RDS<br>
  <details>
  <summary>description</summary>
  <blockquote>
   Library reference spectra files. See [specifications](https://github.com/EBI-Metabolights/SAFER-NMR/wiki/Reference-Library-Data)<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>description</summary>
 <blockquote>
  File information for pipeline inputs<br>
 </blockquote>
 </details>
</blockquote>
</details>

<details>
<summary>corrpockets</summary>
<blockquote>
 <details>
 <summary>half.window</summary>
 <blockquote>
  0.06<br>
  <details>
  <summary>description</summary>
  <blockquote>
   1/2 initial tolerance for resonance pairs; this is in PPM<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>noise.percentile</summary>
 <blockquote>
  0.99<br>
  <details>
  <summary>description</summary>
  <blockquote>
   type of noise cutoff; higher is looser (more noise). <br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>only.region.between</summary>
 <blockquote>
  - -1.0 <br>
  - 11.0 <br>

  <details>
  <summary>description</summary>
  <blockquote>
   only run corrpocketpairs on this region (e.g. c(-1, 11) - not necessary, but only protofeatures in this region will be STORM'd<br>
   these can be written on one line as ```!expr c(-1, 11)```, or on two in this form:<br>
   ```- -1```<br>
   ```- 11```<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>rcutoff</summary>
 <blockquote>
  0.5<br>
  <details>
  <summary>description</summary>
  <blockquote>
   Pearson correlation coefficient (r) cutoff for considering correlation peaks in protofeature extraction. <br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>description</summary>
 <blockquote>
  Protofeature generation parameters. These can be set relatively permissively. See [algorithm details](https://github.com/EBI-Metabolights/SAFER-NMR/wiki/How-FSE-works)<br>
 </blockquote>
 </details>
</blockquote>
</details>

<details>
<summary>storm</summary>
<blockquote>
 <details>
 <summary>correlation.r.cutoff</summary>
 <blockquote>
  0.7<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>q</summary>
 <blockquote>
  0.01<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>b</summary>
 <blockquote>
  1.5<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>number.of.plots</summary>
 <blockquote>
  250<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>description</summary>
 <blockquote>
  description<br>
 </blockquote>
 </details>
</blockquote>
</details>

<details>
<summary>tina</summary>
<blockquote>
 <details>
 <summary>bounds</summary>
 <blockquote>
  -1<br>
  11<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>min.subset</summary>
 <blockquote>
  5<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>prom.ratio</summary>
 <blockquote>
  0.3<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>do.clustering</summary>
 <blockquote>
  FALSE<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>clustering</summary>
 <blockquote>
  <details>
  <summary>max.eps</summary>
  <blockquote>
   50<br>
   <details>
   <summary>description</summary>
   <blockquote>
    description<br>
   </blockquote>
   </details>
  </blockquote>
  </details>

  <details>
  <summary>minPts</summary>
  <blockquote>
   2<br>
   <details>
   <summary>description</summary>
   <blockquote>
    description<br>
   </blockquote>
   </details>
  </blockquote>
  </details>

  <details>
  <summary>eps.stepsize</summary>
  <blockquote>
   0.01<br>
   <details>
   <summary>description</summary>
   <blockquote>
    description<br>
   </blockquote>
   </details>
  </blockquote>
  </details>

  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>plots</summary>
 <blockquote>
  <details>
  <summary>max.plots</summary>
  <blockquote>
   600<br>
   <details>
   <summary>description</summary>
   <blockquote>
    description<br>
   </blockquote>
   </details>
  </blockquote>
  </details>

  <details>
  <summary>filtered.out</summary>
  <blockquote>
   TRUE<br>
   <details>
   <summary>description</summary>
   <blockquote>
    description<br>
   </blockquote>
   </details>
  </blockquote>
  </details>

  <details>
  <summary>filtered.features</summary>
  <blockquote>
   TRUE<br>
   <details>
   <summary>description</summary>
   <blockquote>
    description<br>
   </blockquote>
   </details>
  </blockquote>
  </details>

  <details>
  <summary>cleaned.clusters</summary>
  <blockquote>
   TRUE<br>
   <details>
   <summary>description</summary>
   <blockquote>
    description<br>
   </blockquote>
   </details>
  </blockquote>
  </details>

  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>description</summary>
 <blockquote>
  description<br>
 </blockquote>
 </details>
</blockquote>
</details>

<details>
<summary>matching</summary>
<blockquote>
 <details>
 <summary>cluster.profile</summary>
 <blockquote>
  representative.feature<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>ref.sig.SD.cutoff</summary>
 <blockquote>
  0.01<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>max.hits</summary>
 <blockquote>
  5<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>r.thresh</summary>
 <blockquote>
  0.8<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>p.thresh</summary>
 <blockquote>
  0.01<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>filtering</summary>
 <blockquote>
  <details>
  <summary>res.area.threshold</summary>
  <blockquote>
   0.25<br>
   <details>
   <summary>description</summary>
   <blockquote>
    description<br>
   </blockquote>
   </details>
  </blockquote>
  </details>

  <details>
  <summary>ppm.tol</summary>
  <blockquote>
   0.1<br>
   <details>
   <summary>description</summary>
   <blockquote>
    description<br>
   </blockquote>
   </details>
  </blockquote>
  </details>

  <details>
  <summary>max.backfits</summary>
  <blockquote>
   1e+08<br>
   <details>
   <summary>description</summary>
   <blockquote>
    description<br>
   </blockquote>
   </details>
  </blockquote>
  </details>

  <details>
  <summary>select</summary>
  <blockquote>
   random<br>
   <details>
   <summary>description</summary>
   <blockquote>
    description<br>
   </blockquote>
   </details>
  </blockquote>
  </details>

  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>description</summary>
 <blockquote>
  description<br>
 </blockquote>
 </details>
</blockquote>
</details>

<details>
<summary>par</summary>
<blockquote>
 <details>
 <summary>ncores</summary>
 <blockquote>
  48<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>type</summary>
 <blockquote>
  FORK<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>description</summary>
 <blockquote>
  description<br>
 </blockquote>
 </details>
</blockquote>
</details>

<details>
<summary>galaxy</summary>
<blockquote>
 <details>
 <summary>enabled</summary>
 <blockquote>
  FALSE<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>description</summary>
 <blockquote>
  description<br>
 </blockquote>
 </details>
</blockquote>
</details>

<details>
<summary>debug</summary>
<blockquote>
 <details>
 <summary>enabled</summary>
 <blockquote>
  FALSE<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>throttle_features</summary>
 <blockquote>
  100<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>all.outputs</summary>
 <blockquote>
  TRUE<br>
  <details>
  <summary>description</summary>
  <blockquote>
   description<br>
  </blockquote>
  </details>
 </blockquote>
 </details>

 <details>
 <summary>description</summary>
 <blockquote>
  description<br>
 </blockquote>
 </details>
</blockquote>
</details>


