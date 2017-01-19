# Baseline and background correction of a dataset recorded in profile mode

The method doBaselinePrf in the Finnee class is used to correct a full dataset from baseline drift and background noise. Supposing a Finnee object called myFinnee, this method should be called by

> myFinnee = myFinnee(dts, par4bas)

where dts is the index to the dataset of interest (usually 1) and par4bas is a structure that contains all the necessary information. Various step are necessary to fill the par4bas structure.

## Selection of the -m-/-z- of interest


***
**Up&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Basic operation with Dataset](https://github.com/glerny/Finnee2016/wiki/Basic-operation-with-Dataset)  
**Next&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Centroid algorithms](https://github.com/glerny/Finnee2016/wiki/Centroid_algorithms)   
**Previous&nbsp;&nbsp;:**  [Filtering](https://github.com/glerny/Finnee2016/wiki/Filtering)  
***
**Related to:**