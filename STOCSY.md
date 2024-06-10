When trying to computationally identify signatures in complex data, the first approach is typically Statistical TOtal Correlation SpectroscopY (STOCSY). The idea here is to simulate a TOCSY experiment:

TOCSY
- uses pulse sequence to probe intramolecular 1H peak interactions
- more intense peaks represent stronger connections between protons
- 2D experiment where each peak is probed for interaction with each other peak (axes are 1H, 1H)

STOCSY
- uses inherent variation between samples in a dataset to probe intramolecular 1H peak interactions
- usually colormapped for correlation value (redder peaks are more strongly correlated with the driver)
- usually done in 1D (like selecting a single row from a TOCSY)
- covariance intensity more faithfully represents actual peak shape than correlation; correlation tells you 'where', covariance tells you 'what'
- can be 2D, but peak shifting blurs result

A typical 