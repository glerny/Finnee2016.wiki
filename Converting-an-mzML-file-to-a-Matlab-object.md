The built-in Matlab function [xmlread] (https://www.mathworks.com/help/matlab/ref/xmlread.html) allows to load XML documents (such as mzML files). However, this function is problematic with very large files; the information is not easily accessible in the resulting object. Finnee2016 used three different objects to organise the information. Moreover, MS data are not stored in the object, but in additional binary files, this allows working efficiently with large files as spectra only loaded when needed.  

# The Finnee object

The [Finnee class] (https://github.com/glerny/Finnee2016/wiki/Finnee(class)) is the entry object for Finnee2016 and contains all recorded information about a single [X-HRMS] (https://github.com/glerny/Finnee2016/wiki/definition_of_terms/## X-HRMS) run. A new Finnee object should be created for each run entering the following line in the command window

> myFinnee = Finnee;

If entered without any option (as it is on top), you will be asked to:  
1. Select the mzML file  
2. Select a folder of destination  
3. Enter a generic name  

The creation of the Finnee object can take few minutes (use Ctrl-c if you want to abort). All information are stored in a new folder with name is the one given in 3, with a ´.fin´extension. This folder contains the Matlab file ‘myFinnee.mat’ and one or more large files with a random name. Those are the binary data files. The variable myFinnee should also be in your workspace with as value *‘1x1Finnee’*. In Matlab, you can easily interact with the variables. For example, right-clicking on *myFinnee* allows you to rename it. If you double left-click on this variable, you should see the five properties associated with this variable.

![Properties of Finnee](https://github.com/glerny/img4wiki/blob/master/propertiesFinnee.gif)  

+ mzMLDump  is a structure that contains information initially presents in the mzML file
+ Path2Fin is the location and name of the Finnee directory 
+ FileID is the generic name
+ options is the [Options4Finnee object] (https://github.com/glerny/Finnee2016/wiki/Options4Finnee(class)) that summarises the options related to the Finnee object
+ Datasets is an array of object [Dataset] (https://github.com/glerny/Finnee2016/wiki/Dataset(class)).
For more information about the different properties as well as the methods associated with this object you can check the detailed description of [Finnee] (https://github.com/glerny/Finnee2016/wiki/Finnee(class))

# The Dataset object

![Properties of Dataset](https://github.com/glerny/img4wiki/blob/master/propertiesDataset.gif)   

# The Trace object

![Properties of Trace](https://github.com/glerny/img4wiki/blob/master/propertiesTrace.gif)   



***
**Up&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [mzML files](https://github.com/glerny/Finnee2016/wiki/mzML-files)  
**Next&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Converting an mzML file to a Matlab object] (https://github.com/glerny/Finnee2016/wiki/Converting an mzML file to a Matlab object)   
**Previous&nbsp;&nbsp;:**  [How to convert proprietary files to mzML](https://github.com/glerny/Finnee2016/wiki/How-to-convert-proprietary-files-to-mzML)  
***
**Related to:**  

