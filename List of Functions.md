# Functions in 'otolith' package

- [Image processing and landmark processing](https://github.com/jinyung/otolith/wiki/List-of-Functions#image-processing-and-landmark-sampling)

- [Utility](https://github.com/jinyung/otolith/wiki/List-of-Functions#utility)

- [Morphometrics](https://github.com/jinyung/otolith/wiki/List-of-Functions#morphometrics)

- [Evaluation of classification](https://github.com/jinyung/otolith/wiki/List-of-Functions#evaluation-of-classification)

- [Search and Predict](https://github.com/jinyung/otolith/wiki/List-of-Functions#search-and-predict)

- [Defunct](https://github.com/jinyung/otolith/wiki/List-of-Functions#defunct)

-----

### Image processing and landmark sampling

Function        | Description
----------------|------------
`loadimg`       |Load images into R 
`extractout`    |Extract otolith outline from the image
`comb`	        |Sample 'comb'-style curvilinear semilandmarks
`equaldist` 	|Sample 'equally spaced'-style curvilinear semi-landmarks
`reland` 	|Re-arrage semi-landmark configuration
`img2landmark`  |Convert image to semi-landmarks (all-in-one wrapper)
`runmacro` 	|Launch ImageJ shape indices calculation macro


### Utility

Function        | Description
----------------|------------
`readcurvi` 	|Read curvilinear semi-landmarks file
`routine1` 	|Process shape descriptor files
`getclass`      |Extract class name from landmark configurations

### Morphometrics

Function        | Description
----------------|------------
`rGPA` 	        |Generalized Procrustes analysis routine
`rNEF` 	        |Normalized elliptical Fourier analysis routine
`sprdist` 	|Calculate within species Procrustes distance
`plotallo`      |Plot allometric deformation

### Evaluation of classification

Function             | Description
---------------------|------------
`agglda`             |Aggregate LDA models based on iterated k-fold resampling
`kfcv` / `kfcv2`     |k-fold cross-validation
`mrkfcv` / `mrkfcv2` |Multiple-run k-fold cross-validation
`pccv` 	             |Optimize PC number
`harcv` 	     |Optimize harmonics number
`threcv` 	     |Optimize threshold on posterior probability
`selectdim` 	     |Select training data dimension

### Search and Predict

Function        | Description
----------------|------------
`otosearch`  	|Search new specimens' configuration against project database
`otopred` 	|Predict new samples based on classification models
`saveproj` 	|Save a project
`updateproj` 	|Update the project

### Defunct

Function        | Description
----------------|------------
`checkart` 	|Check outline artifact
`checkOrder` 	|Check outline order
`orderOutline` 	|Order outline pixels
`routine2` 	|Process outline and sample semi-landmarks

-----

*go back to [top](https://github.com/jinyung/otolith/wiki/List-of-Functions#functions-in-otolith-package)