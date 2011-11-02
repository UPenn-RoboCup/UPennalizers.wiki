Color segmentation/classification is an essential step in the vision system. We implement this using a _look-up table_ (LUT). The LUT is a mapping between the YUV pixel values to a color label. (When we use the term, _COLORTABLE_, it is synonymous with the LUT).





## MATLAB Colortable Utility

We provide a MATLAB utility in _Lib/Util/Matlab/colortable_ to aid in this process. A color classifier can be constructed in a number of different ways, the utility we provide uses a Gaussian Mixture Model to train the classifier.


## Log Files

The first step in 