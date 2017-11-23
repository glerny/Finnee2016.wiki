# Data architecture of Finnee
With high-resolution mass spectrometry, mzML files are often larger than 1 GB. Such files can be open using specialised editors such as [EmEditor](https://en.wikipedia.org/wiki/EmEditor "EmEditor"). mzML files are structured text files where tags and attributes allow organising the information. To find specific information, ones need to scan the files for a specific tag and attribute as defined by the [HUPO mzML Specification](http://www.psidev.info/mzml_1_0_0%20 "mzML"). While mzML files could be used directly, this is not efficient when working with Matlab. Finnee used various objects to organise the information in an optimised way for Matlab. The finnee toolbox used binary files to store MS scans. In this ways, every transformation can be recorded without needing to load very large files on memory. However, it is necessary to first process the mzML file. This is done via the creation of the Finnee object **myFinnee**.

# Creating the Finnee Object with the GUI
The Finnee object can be done via running the following command

    > myFinnee = Finnee;

if used without options, the command Finnee will run a graphic user interface (GUI) and ask for  

1.  the location and name of the mzML file  

![select mzML file](https://github.com/glerny/img4wiki/blob/master/0103/FinneeGUI_selectFile.gif)  
  
1. A generic name for the destination folder  

![choose folder name](https://github.com/glerny/img4wiki/blob/master/0103/FinneeGUI_selectName.gif)  
  
1. A location for the destination folder  

![choose folder location](https://github.com/glerny/img4wiki/blob/master/0103/FinneeGUI_selectFile.gif)  
  
The process can take up to 30 mins, depending on the size of the mzML file and specificities of the computer. After completion a new folder with the extension .fin will have been created, this folder the Matlab object myFinnee.mat and binary file with a random name.  

![resulting file](https://github.com/glerny/img4wiki/blob/master/0103/FinneeGUI_resultingFolder.gif)  
  
The binary file contains all MS scans, myFinnee records the index to those data. The resulting binary file is half the size of the original mzML file. File within the .fin folder should not be moved, renamed or deleted. 

# Creating the Finnee Object with options

The Finnee command may be run with various options. The general command is as follow:

    myFinnee = Finnee(options1, param1, options1, param2,...)

where options can be as follow:  

- *'overwrite'*. No parameters; delete first the folder .fin if any exist  
- *'fileIn'*. param is the full path to the mzML file  
- *'folderOut'*. param is the path to the destination folder  
- *'tLim'*. param is a 2x1 array of reals. param(1) is the starting time at which the scans should be recorded and param(2) then ending time.
- *'spikes'*. param is an integer equal to 0 to 3 (default value: 1). With this option, spikes will be removed for each MS scans before recording, where spikes are series of non-zeroes intensities, delimited by zeros intensities values, whose number of points is less or equal that param. By default, singleton points (param = 1) are removed.


# Batch creation

Using options with the Finnee command allows batch creation. For example, using the followingg script:

    [file, path] = uigetfile('*.mzML', 'MultiSelect', 'on'); % load multiple mzML files (they should all 
                                                             % be in the same folder)
    folderOut = uigetdir();                                     % get the destination folde
    for ii = 1:length(file)                                  % loop on each mzML file
        ii, datetime                                         % follow the routine
        [~, fileID, ~] = fileparts(file{ii});                % generic name for the finne folder, here name
                                                             % of the mzML file with the .fin extension
        myFinnee   = Finnee('overwrite', ...
                     'tLim', [0 30],     ...
                     'fileIn', fullfile(path, file{ii}),...
                     'folderOut', folderOut, ...
                     'fileID', fileID);
    end

# Loading and saving
Finnee objects are saved automatically at creation or when a new dataset is added.To load a Finnee object, you can either use

    load('(the full path)\myFinnee.mat')

or you can load the .fin folder using browse for folder, and double click on myFinnee.mat

![loading Finnee](https://github.com/glerny/img4wiki/blob/master/0103/loadFinnee.gif)  

 
***
**Up&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Where to start?](https://github.com/glerny/Finnee2016/wiki/Where-to-start%3F)  
**Next&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Profile and spectrum](https://github.com/glerny/Finnee2016/wiki/Profile-and-spectrum)  
**Previous&nbsp;&nbsp;&nbsp;:** [mzML files](https://github.com/glerny/Finnee2016/wiki/mzML-files)  
***