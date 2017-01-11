Once a mzML file has been obtained, this file needs to be deciphered and stored in Matlab objects. The [Finnee] (https://github.com/glerny/Finnee2016/wiki/Finnee(class)) class is the entry object and will contain all information about the run. The command to create a Finnee object is you double-left click on myFinnee you should see a list of properties.


> myFinnee = Finnee;

If entered without any option (as it is on top), the user will be asked to  
1. Select the mzML file  
2. Select a folder of destination  
3. Enter a generic name  

The creation of the Finnee object can take few minutes (use Ctrl-c if you want to abort). Upon completion, a new folder will be created with the name entered in 3 and with a .fin extension. This folder will contain a file named myFinnee.mat and one or more large files with a random name. The variable myFinnee should also be in your workspace. This variable can be freely renamed. 

# The Finnee object

myFinne is a Finnee object. If you double left click on this variable you should see 5 properties associated with this variable.

![Properties of Finnee](https://github.com/glerny/img4wiki/blob/master/propertiesFinnee.gif)  

[mzMLDump] (https://github.com/glerny/Finnee2016/wiki/Finnee(class)) is a structure where all information that were present in the mzML file have been copied, Path2Fin is the location of the directory, FileID is the generic name, [options] (https://github.com/glerny/Finnee2016/wiki/Options4Finnee(class)) is an object that contain all options that have been used to create Finnee and Datasets is an array of object [Dataset] (https://github.com/glerny/Finnee2016/wiki/Dataset(class)).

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