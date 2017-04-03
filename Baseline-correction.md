# Baseline correction of a dataset recorded in profile mode

The method BaselineCorrection in the Finnee class is used to correct a full dataset, recorded in profile mode, from baseline drift. While the baseline correction could be used with the original dataset, better results are obtained if a noise corrected dataset is used. The algorithms is called using

> myFinnee = myFinnee.BaselineCorrection(dts)

where dts is the index to the dataset of interest (usually 2).

## Selection of the m/z of interest

The first step in the background correction is the selection of the m/z values corresponding to profiles that should be corrected for baseline drift. This is done graphically using a frequency distribution. This represents for every m/z, the % of non-zeros values. m/z that contains the only contribution for ions that originate from separated species will have a low % of nonzeros values unlikes m/z at which ions present in the mobile phase or BGE are detected. Ideally, the threshold should be between 30 and 50%

![FrequencyDistribution]
(https://github.com/glerny/img4wiki/blob/master/0402/frequencyDistribution.gif) 

The adequacy of the chosen threshold can be verified in the next step where the base peak profile (BPP) constructed using (top) m/z that will be corrected for baseline drift is compared with the BPP (bottom) constructed with uncorrected m/z. Ideally, as shown bellow, the baseline of the bottom profile should be close to zero. 

![Results]
(https://github.com/glerny/img4wiki/blob/master/0402/selectionmz.gif) 


## Baseline and background correction parameters

The baseline function should then be selected and the parameters optimised. It is recommended to try with different profiles.

![setBslParameters](https://github.com/glerny/img4wiki/blob/master/0402/baselinemethod.gif) 


It is recommanded to use the noise removal filter before and after baseline correction.

***
**Up&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Basic operation with Dataset](https://github.com/glerny/Finnee2016/wiki/Basic-operation-with-Dataset)  
**Next&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Centroid algorithms](https://github.com/glerny/Finnee2016/wiki/Centroid_algorithms)   
**Previous&nbsp;&nbsp;:**  [Filtering](https://github.com/glerny/Finnee2016/wiki/Filtering)  
***
**Related to:**