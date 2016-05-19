# Current release

##v0.2.3 release

**Notes**

- minor corrections on terms used for configuration types

**Files:**

File name|description
------|------
[otolith_0.2.3_manual.pdf](https://bitbucket.org/jinyung/otolith/downloads/otolith_v0.2.3_manual.pdf)|the pdf manual of the package
[otolith_0.2.3.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.3.zip?pk=438169)|the package binary .zip  
[otolith_0.2.3.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.3.zip?pk=438170)|the package binary .zip *bundled with [ImageJ](http://imagej.nih.gov/ij/)*
[otolith_0.2.3.tar.gz](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.3.tar.gz)|the package source .tar.gz

-----

# Previous releases

[v0.2.2 release](https://bitbucket.org/jinyung/otolith/wiki/Release#markdown-header-v022-release)

[v0.2.1 release](https://bitbucket.org/jinyung/otolith/wiki/Release#markdown-header-v021-release)

[v0.2.0 release](https://bitbucket.org/jinyung/otolith/wiki/Release#markdown-header-v020-release)

[v0.1.1 release](https://bitbucket.org/jinyung/otolith/wiki/Release#markdown-header-v011-release)

-----

##v0.2.2 release

**Notes**

- `otopred` now supports prediction using combination of multiple views.
- Bugs in visual display of search result in `otosearch` fixed

**Files:**

File name|description
------|------
[otolith_0.2.2_manual.pdf](https://bitbucket.org/jinyung/otolith/downloads/otolith_v0.2.2_manual.pdf)|the pdf manual of the package
[otolith_0.2.2.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.2.zip?pk=417786)|the package binary .zip  
[otolith_0.2.2.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.2.zip?pk=417791)|the package binary .zip *bundled with [ImageJ](http://imagej.nih.gov/ij/)*
[otolith_0.2.2.tar.gz](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.2.tar.gz)|the package source .tar.gz

-----

##v0.2.1 release

**Notes**

- Addition of `agglda`, a function to aggregate LDA models, comes with thresholding features.
- Sliding semi-landmark method is now supported by `otopred` for prediction (but not for `otosearch` due to speed issue). *Note:* Require latest update of `Morpho` package from its [GitHub project page](https://github.com/zarquon42b/Morpho)
- Addition of individual specimen prediction performance feature in `mrkfcv`. Useful for spotting problematic specimen/ outlier in training data
- `otosearch` now comes with graphical display of shapes of query and their search matches.
- Progress monitoring bug fixed

**Files:**

File name|description
------|------
[otolith_0.2.1_manual.pdf](https://bitbucket.org/jinyung/otolith/downloads/otolith_v0.2.1_manual.pdf)|the pdf manual of the package
[otolith_0.2.1.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.1.zip?pk=396534)|the package binary .zip  
[otolith_0.2.1.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.1.zip?pk=396535)|the package binary .zip *bundled with [ImageJ](http://imagej.nih.gov/ij/)*
[otolith_0.2.1.tar.gz](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.1.tar.gz)|the package source .tar.gz

-----

##v0.2.0 release

**Notes**

* Addition of `loadimg` and `extractout` functions to read images and perform outline extraction in R, respectively
* `img2landmark` wrapper function is added to batch covert otolith images to semi-landmarks directly
* ImageJ macro is reduced to calculation of shape indices only, as outline extraction is taken over by `extractout`. It is renamed to `batch_shape_indices_macro.ijm` 
* `runmacro` now automatically detect whether a bundled ImageJ version is installed
* `routine2`, `checkart`, `checkOrder`, `orderOutline` are made defunct in this release
* `otosearch` and `otopred` now accepts multiple types of input (path to images/ folder/ .tps files), and the type is automatically recognized.  
* Interactive input window is added to several functions for easier file selection
* Help files for similar topics are combined 
* Improved progress monitoring (in console output) for time-consuming functions

**Files:**

File name|description
------|------
[otolith_0.2.0_manual.pdf](https://bitbucket.org/jinyung/otolith/downloads/otolith_v0.2.0_manual.pdf)|the pdf manual of the package
[otolith_0.2.0.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.0.zip?pk=383037)|the package binary .zip  
[otolith_0.2.0.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.0.zip?pk=383041)|the package binary .zip *bundled with [ImageJ](http://imagej.nih.gov/ij/)*
[otolith_0.2.0.tar.gz](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.0.tar.gz)|the package source .tar.gz

-----

## v0.1.1 release  

**Notes**

*'otolith' package v0.1.1* is a pre-release for testing purpose.

**Files:**

File name|description
------|------
[otolith_v0.1.1_manual.pdf](https://bitbucket.org/jinyung/otolith/downloads/otolith_v0.1.1_manual.pdf)|the pdf manual of the package
[otolith_0.1.1.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.1.1.zip?pk=383020)|the package binary .zip *bundled with [ImageJ](http://imagej.nih.gov/ij/)*
[otolith_0.1.1.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.1.1.zip?pk=383021)|the package binary .zip     

-----

*go back to [top](https://bitbucket.org/jinyung/otolith/wiki/Release#markdown-header-current-release) or [Home](https://bitbucket.org/jinyung/otolith/wiki/Home)*