# Converting a profile mode dataset to centroid mode dataset
## Profile vs Centroid datasets

Originally, MS scans are classically recorded as a continuous trace where each ion is visualised as a Gaussian peak. MS peak widths are related to the mass analyser [resolving power](http://fiehnlab.ucdavis.edu/projects/seven-golden-rules/mass-resolution). Accurate masses are obtained via centroid algorithms that will detect in every scans all peaks and calculate for each peak, its position (centre or apex) and maximum intensity. Centroid algorithms allow transforming a profile spectrum to a centroid spectrum where only the position and intensity of each peak is recorded. This permit not only to decrease the size of the file by a factor 10 to 100 but also to obtain an accurate and precise measurement of the position of every peak. Centroid datasets are usually processed by the MS software. 
 
***
**Up&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Basic operation with Dataset](https://github.com/glerny/Finnee2016/wiki/Basic-operation-with-Dataset)  
**Next&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:**    
**Previous&nbsp;&nbsp;:**  [Baseline and noise correction](https://github.com/glerny/Finnee2016/wiki/Baseline-and_noise-correction)  
***
**Related to:**