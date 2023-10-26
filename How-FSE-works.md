## Features in 1D NMR

Here are some 'levels' at which this could be done:
* full-resolution spectrum, element-by-element
  * very detailed
  * zero information loss
  * too specific to be practical
  * alignment issue
* picked peak (resonance) maxima
  * easily computed features
  * very low data size
  * efficient matching algorithms (Hungarian linear assignment) and scoring (Jaccard)
  * not very specific (features only distinguished by chemical shift axis position)
  * alignment issue
* Bins/buckets
  * generally pretty good, but still have alignment issues
  * how many resonances to include?
  * what if different peaks appear in different spectra, but in the same place?
* ML-generated classification and/or feature extraction
  * needs training data
  * can be difficult to interpret
* fitted peak shapes
  * difficult optimization problem
  * laborious reference database construction

## 