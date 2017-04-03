# Baseline correction of a dataset recorded in profile mode

The method BaselineCorrection in the Finnee class is used to correct a full dataset, recorded in profile mode, from baseline drift. While the baseline correction could be used with the original dataset, better results are obtained if a noise corrected dataset is used. The algorithms is called using

> myFinnee = myFinnee.BaselineCorrection(dts)

where dts is the index to the dataset of interest (usually 2).

## Selection of the m/z of interest

The first step in the background correction is the selection of the m/z values corresponding to profiles that should be corrected for baseline drift. This is done graphically using a frequency distribution. This represents for every m/z, the % of non-zeros values. m/z that contains the only contribution for ions that originate from separated species will have a low % of nonzeros values unlikes m/z at which ions present in the mobile phase or BGE are detected. Ideally the threshold should be between 30 and 50%

## Baseline and background correction parameters

The baseline function, its parameters and the parameters for background noise removal can be optimised using the setBslParameters method. Entering

> myO4B.setBslParameters 

will launch a graphic user interface (GUI) to select the baseline correction method

![setBslParameters](https://github.com/glerny/img4wiki/blob/master/select%20baseline.gif) 

The top panel is dedicated to the baseline function and associated parameters, the bottom panel to the noise removal parameters. Profiles are randomly selected, it is remanded to verify that the selected parameters allow correcting, at least ten differents profiles. Different baselines functions can be tested (None, PF (polynomial fitting), arPLS, arPLS2 (modified arPlS)...). Noise removal is performed using a moving window. The size of the window is determined by the   _WDZ_ parameter. For each point, in all intensities within a square of sides equal to 2*WDZ + 1 and centred around the data of interest are lower than 3 times the noise threshold, then the intensity of the data of interest is arbitrary set to zero. The initial value of the noise threshold is estimated using the _m_/_z_ channels below threshold (_i_) but can be modified. When hitting this figure, the par4bas structure will be created in the workspace; par4bas  summarised all needed parameters.

## Baseline correction, example with the Urine CE-TOFMS dataset

To the following command should be used to do the baseline correction (dependent on the size of the file, the baseline function and the number of profiles to correct, this can take time):

>  myFinnee = myFinnee.doBaselinePrf(1, par4bas);

(or 2 if dataset 2...). Upon completion, a new dataset will be created within the Finnee object. 

> length(myFinnee.Datasets)
> ans =
>      2

It is possible to repeat the process with different baseline parameters if this case for each trial a new dataset will be created. As example using [Urine CE-TOFMS dataset] (https://data.mendeley.com/datasets/cb4hv9cp2c/2) in profile mode and, with the following parameters for par4bas
~~~~
    .type      = 'arPLS2'
    .parameter = 1000000
    .obj
       ...
       .Fmin   = 10
       .Fmax   = 70
       ...
     .noise    = 10
     .wdz      = 3
~~~~

The full correction took 1.5 min. While the original profile data file was 217 MB, the corrected file is 10 MB. Finnee2016 allows to easily compare the results.

> myFinnee.Datasets{1}.BPP.plot

![BPP1](https://github.com/glerny/img4wiki/blob/master/BPP1.gif)


> myFinnee.Datasets{2}.BPP.plot

![BPP2](https://github.com/glerny/img4wiki/blob/master/BPP2.gif)

> myFinnee.Datasets{1}.getSpectra([13.77 14.03]).plot

![sptrum1](https://github.com/glerny/img4wiki/blob/master/spectr1.gif)

> myFinnee.Datasets{2}.getSpectra([13.77 14.03]).plot

![sptrum2](https://github.com/glerny/img4wiki/blob/master/spectr2.gif)


***
**Up&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Basic operation with Dataset](https://github.com/glerny/Finnee2016/wiki/Basic-operation-with-Dataset)  
**Next&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Centroid algorithms](https://github.com/glerny/Finnee2016/wiki/Centroid_algorithms)   
**Previous&nbsp;&nbsp;:**  [Filtering](https://github.com/glerny/Finnee2016/wiki/Filtering)  
***
**Related to:**