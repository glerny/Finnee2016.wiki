# Introduction

The Finnee object is the main object of the toolbox. It contains all necessary informations about the file as well as one or more dataset objects.

# Properties
- **.FileID**: The generic name for the Finnee folder.
- **.DateOfCreation**: The date of creation.
- **.FileIn**: The full path to the original mzML file.
- **.Datasets**: An array of Dataset objects.
- **.Options**: Options used by the creator method.
- **.Path2Fin**: The path 2 the finnee folder.
- **.MZMLDump**: All the information (excluding scans) that were on the mzML file.

# Methods   
### Finnee   
The creator method. For more information see [Converting an mzML file to a Matlab object](https://github.com/glerny/Finnee2016/wiki/Converting-an-mzML-file-to-a-Matlab-object).   

### save   
Using this command Will save the Finnee object in the path defined by obj.Path2Fin with the name myFinnee.mat. It is important not to change this name because it allow to automatise the processing of multiple Finnee objects. For example, see []().   

### remDataset   
To be done.   

### duplicateFinnee   
To be done.   

### queryMZMLDump   
allow to recover information from obj.MZMLDump. Should be used as `myFinnee.queryMZMLDump(string)`.  
string can be 'all' or any id from the MS [control vocabulary](http://psidev.cvs.sourceforge.net/viewvc/psidev/psi/psi-ms/mzML/controlledVocabulary/psi-ms.obo). For example, with the [CE-TOFMS data from a urine sample ](https://data.mendeley.com/datasets/cb4hv9cp2c/2), 

    myFinnee.queryMZMLDump('MS:1000128')

gives  

    <cvParam cvRef="MS" accession="MS:1000128" name="profile spectrum"/>



### exportAs   
To be modified. Allow exporting any dataset as a mzML file. should be used as `myFinnee.exportAs(n)`, where n is the indice to the dataset to export.   

### align2newMZ   

### filterDataset   

### BaselineCorrection   

### doCentroid   


## 
***
**Up&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Trace, Dataset and Finnee objects](https://github.com/glerny/Finnee2016/wiki/Trace,-Dataset-and-Finnee-objects)  
**Next&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Correcting a Dataset](https://github.com/glerny/Finnee2016/wiki/Correcting-a-Dataset)  
**Previous:** [Datasets: properties and methods](https://github.com/glerny/Finnee2016/wiki/Datasets:-properties-and-methods)  
***