# List of releases

* [v0.2.0 release](https://bitbucket.org/jinyung/otolith/wiki/edit/Release#markdown-header-v020-release)
* [v0.1.0 release](https://bitbucket.org/jinyung/otolith/wiki/edit/Release#markdown-header-v011-pre-release)

*go back to [Home](https://bitbucket.org/jinyung/otolith/wiki/Home)*

-----
#v0.2.0 release

**Notes**

* addition of `loadimg` and `extractout` functions to read images and perform outline extraction in R, respectively
* `img2landmark` wrapper function is added to batch covert otolith images to semi-landmarks directly
* ImageJ macro is reduced to calculation of shape indices only, as outline extraction is taken over by `extractout`. It is renamed to `batch_shape_indices_macro.ijm` 
* `runmacro` now automatically detect whether a bundled ImageJ version is installed
* `routine2`, `checkart`, `checkOrder`, `orderOutline` are made defunct in this release
* `otosearch` and `otopred` now accepts multiple types of input (path to images/ folder/ .tps files), and the type is automatically recognized.  
* Interactive input window is added to several functions for easier file selection
* Help files for similar topics are combined 
* improved in console progress monitoring for time-consuming functions

**Files:**

File name|description
------|------
[otolith_0.2.0_manual.pdf](https://bitbucket.org/jinyung/otolith/downloads/otolith_v0.2.0_manual.pdf)|the pdf manual of the package
[otolith_0.2.0.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.0.zip?pk=383037)|the package binary .zip  
[otolith_0.2.0.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.0.zip?pk=383041)|the package binary .zip *bundled with ImageJ*
[otolith_0.2.0.tar.gz](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.2.0.tar.gz)|the package source .tar.gz

*go back to [list](https://bitbucket.org/jinyung/otolith/wiki/edit/Release#markdown-header-list-of-releases)*

-----

# v0.1.1 pre-release  

**Notes**

*'otolith' package v0.1.1* is a pre-release for testing purpose.

**Files:**

File name|description
------|------
[otolith_v0.1.1_manual.pdf](https://bitbucket.org/jinyung/otolith/downloads/otolith_v0.1.1_manual.pdf)|the pdf manual of the package
[otolith_0.1.1.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.1.1.zip?pk=383020)|the package binary .zip *bundled with ImageJ*
[otolith_0.1.1.zip](https://bitbucket.org/jinyung/otolith/downloads/otolith_0.1.1.zip?pk=383021)|the package binary .zip     

*go back to [list](https://bitbucket.org/jinyung/otolith/wiki/edit/Release#markdown-header-list-of-releases)*

-----

