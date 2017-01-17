In [x-HRMS] () analysis extracted ion profiles [EIP] () is one of the most interesting tools. By filtrating the dataset around a well defined _m_/_z_ interval, it allows extracting a signal that is specific to one ionized species (molecular ions, adducts...) of a separated compounds. The principle is simple and can readily be done using the Traces objects. For example

~~~~
TimeAxe =  myFinnee.Datasets{1}.TimeAxe.Data;      %get the time axe from dataset 1
for ii = 1:length(TimeAxe)
    MS = myFinnee.Datasets{1}.ListOfScans{ii}.Data %get MS spectra for each ii
    filter = MS(:,1) > mzmin & MS(:,1) < mzmax     %Find data between mzmin and mzmax
~~~~

***
**Up&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Profile and spectrum](https://github.com/glerny/Finnee2016/wiki/Profile-and-spectrum)  
**Next&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Extracting profile or spectrum](https://github.com/glerny/Finnee2016/wiki/Extracting-profile-or-spectrum)   
**Previous&nbsp;&nbsp;:**  [Profile and spectrum](https://github.com/glerny/Finnee2016/wiki/Profile-and-spectrum)     
***
**Related to:**