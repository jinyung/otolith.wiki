# Install dependencies
Note that not all required packages are available on CRAN.

To install packages from CRAN (within R console):
```
#!R
install.packages("MASS", "mixOmics", "geomorph", "tree", "jpeg", "png", "tiff")
```
For ***EBImage*** package, please install from [Bioconductor webpage](http://www.bioconductor.org/packages/release/bioc/html/EBImage.html) following its instructions*.

-----

# Install *otolith* package 
## using the downloaded package
Download the package zip or source tarball from the [release page](https://bitbucket.org/jinyung/otolith/wiki/Release)**

Install using the following command in R console:

```
#!R

install.packages("<path to download zip/tarball>",repos = NULL)
```

(Edit the <path> to your download destination)

Or in Windows GUI console go to *Packages > Install package(s) from local zip files...* and choose the zip file.

## using *devtools*

First, you need to install the ***devtools*** package if you haven't install it:

```
#!R

install.packages("devtools")
```

Next, install otolith package using the following command:

```
#!R
require(devtools)
install_bitbucket("otolith", "jinyung")
```

-----
*Note: For users of R version > 3.2.0, you may run into problem installing EBImage due to problem of fftwtools, if this happens try [this solution](https://support.bioconductor.org/p/66799/).

**Note: For the zip file (to run in Windows), there are two types, with or without bundled ImageJ. For user wish to use the shape indices, which is run externally in ImageJ, should download the one with ImageJ. For non-Windows user or user already have ImageJ, to use the shape indices macro, just manually put the macro file (`batch_shape_indices_macro.ijm`, inside the ImageJ-macro folder) into the 'macro' folder inside folder of ImageJ program.

*go back to [Home](https://bitbucket.org/jinyung/otolith/wiki/Home)*