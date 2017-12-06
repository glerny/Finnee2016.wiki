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
allow to recover information from obj.MZMLDump. should be used as `myFinnee.queryMZMLDump(string)`. 
string can be 'all' or any keywords. For example, with the [CE-TOFMS data from a urine sample ](https://data.mendeley.com/datasets/cb4hv9cp2c/2), 
 `myFinnee.queryMZMLDump('all')`

`<?xml version="1.0" encoding="ISO-8859-1"?>`
`<mzML xmlns="http://psi.hupo.org/ms/mzml" xsi:schemaLocation="http://psi.hupo.org/ms/mzml http://psidev.info/files/ms/mzML/xsd/mzML1.1.0.xsd" version="1.1.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">`
`<cvList count="2">`
`<cv id="MS" fullName="Proteomics Standards Initiative Mass Spectrometry Vocabularies" version="3.48.0" URI="http://psidev.cvs.sourceforge.net/*checkout*/psidev/psi/psi-ms/mzML/controlledVocabulary/psi-ms.obo"/>`
`<cv id="UO" fullName="unit" version="1.20" URI="http://obo.cvs.sourceforge.net/*checkout*/obo/obo/ontology/phenotype/unit.obo?revision=1.20"/>`
`</cvList>`
`<fileDescription>`
`<fileContent>`
`<cvParam cvRef="MS" accession="MS:1000579" name="MS1 spectrum"/>`
`<cvParam cvRef="MS" accession="MS:1000128" name="profile spectrum"/>`
`</fileContent>`
`<sourceFileList count="1">`
`<sourceFile id="sourceFile" location="K:/CurrentData/CE-TOFMS/Unziped/ACID-198-rep1.d" name="analysis.baf">`
`<cvParam cvRef="MS" accession="MS:1000772" name="Bruker BAF nativeID format"/>`
`<cvParam cvRef="MS" accession="MS:1000815" name="Bruker BAF file"/>`
`<cvParam cvRef="MS" accession="MS:1000569" name="SHA-1" value="4fe36408df225a2ad3912e2dbb74b18afd4467f2"/>`
`</sourceFile>`
`</sourceFileList>`
`<contact>`
`<cvParam cvRef="MS" accession="MS:1000586" name="contact name" value=" Administrator"/>`
`<cvParam cvRef="MS" accession="MS:1000590" name="contact organization" value=""/>`
`</contact>`
`</fileDescription>`
`<sampleList count="1">`
`<sample id="sample" name="sample">`
`<userParam name="SampleDescription" value="Sample: HT20 106 F`
`</sample>`
`</sampleList>`
`<softwareList count="3">`
`<software id="exportSoftware" version="3.0.7">`
`<cvParam cvRef="MS" accession="MS:1000717" name="CompassXport"/>`
`</software>`
`<software id="instrumentSoftware" version="1.1.59.0">`
`<cvParam cvRef="MS" accession="MS:1000692" name="Bruker software"/>`
`<userParam name="AcquisitionProgram" value="micrOTOFcontrol"/>`
`</software>`
`<software id="recalibrationSoftware" version="">`
`</software>`
`</softwareList>`
`<instrumentConfigurationList count="1">`
`<instrumentConfiguration id="instrument">`
`<cvParam cvRef="MS" accession="MS:1000702" name="micrOTOF"/>`
`<componentList count="3">`
`<source order="1">`
`<cvParam cvRef="MS" accession="MS:1000073" name="electrospray ionization"/>`
`</source>`
`<analyzer order="2">`
`<cvParam cvRef="MS" accession="MS:1000084" name="time-of-flight"/>`
`</analyzer>`
`<detector order="3">`
`<cvParam cvRef="MS" accession="MS:1000253" name="electron multiplier"/>`
`</detector>`
`</componentList>`
`<softwareRef ref="instrumentSoftware"/>`
`</instrumentConfiguration>`
`</instrumentConfigurationList>`
`<dataProcessingList count="1">`
`<dataProcessing id="exportation">`
`<processingMethod order="1" softwareRef="recalibrationSoftware">`
`<cvParam cvRef="MS" accession="MS:1001485" name="m/z calibration"/>`
`<cvParam cvRef="MS" accession="MS:1000747" name="completion time" value=""/>`
`<userParam name="RecalibrationGuid" value=""/>`
`</processingMethod>`
`<processingMethod order="2" softwareRef="exportSoftware">`
`<cvParam cvRef="MS" accession="MS:1000544" name="Conversion to mzML"/>`
`<cvParam cvRef="MS" accession="MS:1000747" name="completion time" value="2016-09-15T11:10:22"/>`
`</processingMethod>`
`</dataProcessing>`
`</dataProcessingList>`
`<run id="run" defaultInstrumentConfigurationRef="instrument" startTimeStamp="2014-05-26T14:40:50.531+01:00">`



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