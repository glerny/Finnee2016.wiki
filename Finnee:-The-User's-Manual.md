___  
**"The real problem in speech is not precise language. The problem is clear language"**, _Richard Feynman_
___

# Forewords

This wiki is because there is no point of making a good software without clear explanations. Sadly, clear and correct writing does not come easily to all of us; if you detect errors, imprecisions or incoherencies let me know. You can also rectify the wiki and _"push"_ the corrections for me to accept them. 

# What Finnee2016 is
* **A general toolbox.** Finnee was initially though for the clusters plot when using separation techniques hyphenated high-resolution mass spectrometry. Nevertheless, while Finnee2016 will provide the same functionalities, it is aimed to be a general Matlab toolbox dedicate to the postprocessing of hyphenated separation techniques.   
* **A collaborative work.** Or it ought to be… GitHub greatly facilitates collaborative work, do not hesitate to comment, _“fork”_ and _”push”_. If you are not a programmer, we are looking for sets of experiments (especially in “profile spectrum“ format) that can be used to validate or compare algorithms. We are also open to new approaches and can help in concretising them.  
* **An Open project.**  This also means that detail explanations and tutorials are needed. I will try to give precise information in this wiki as well as in the Matlab. Video tutorials can also be made if required.

# What Finnee2016 is not
* **A software.**  Finnee2016 is a Matlab toolbox and cannot be used without a working version of Matlab. It has been programmed with Matlab 2016a, but it may be compatible with older versions. Trial versions of Matlab can be requested from MathWorks. Standalone applications made be done in the future (GUI) if there is a demand for it.
* **A finished product.**  Every classes or function are likely to change.
* **Made by computer geniuses.**  I am a self-taught Matlab programmer, I am aware that the code may not be the most efficient, and I know nothing about “do's and don'ts” of coding but I am always open to constructive criticisms. 

# What Finnee do
* **Extract and visualise the information contained in a dataset.** Finnee is organised using multiple [**objects**](https://www.mathworks.com/discovery/object-oriented-programming.html "oop"), those allow to filter the data, for example, extracted ions profiles ([EIP](https://github.com/glerny/Finnee2016/wiki/Definition-of-terms "Definition of terms")), but also include algorithms to further analyse those data. Objects can be included in a routine or saved as independent objects.
* **Clean datasets from baseline drift and background noise.** Finnee aims to filter the original data to remove the baseline drift and background noise. This not only allows reducing the size by more 95% but also facilitate and improve mining for unknown features-
* **Record every transformation.** Finnee is designed in such a way that every transformation can be recorded. This allows checking for the data integrity at every step.

___
# Content
___
[***1. Where to start***?](https://github.com/glerny/Finnee2016/wiki/Where-to-start%3F)  
&nbsp;&nbsp;[1.1 How to install Finnee2016](https://github.com/glerny/Finnee2016/wiki/How-to-install-Finnee2016)  
&nbsp;&nbsp;[1.2. mzML files](https://github.com/glerny/Finnee2016/wiki/mzML-files)  
&nbsp;&nbsp;[1.3. Converting an mzML file to a Finnee object](https://github.com/glerny/Finnee2016/wiki/Converting-an-mzML-file-to-a-Finnee-object)  

[***2. Trace, Dataset and Finnee objects***](https://github.com/glerny/Finnee2016/wiki/Trace,-Dataset-and-Finnee-objects)  
&nbsp;&nbsp;[2.1. Finnee: Data and properties](https://github.com/glerny/Finnee2016/wiki/Finnee:-Data-and-properties)  
&nbsp;&nbsp;[2.2. Finnee: Methods](https://github.com/glerny/Finnee2016/wiki/Finnee:-Methods)  
&nbsp;&nbsp;[2.3. Dataset: Data and properties](https://github.com/glerny/Finnee2016/wiki/Dataset:-Data-and-properties)  
&nbsp;&nbsp;[2.4. Dataset: Methods](https://github.com/glerny/Finnee2016/wiki/Dataset:-Methods)  
&nbsp;&nbsp;[2.5. Trace: Data and properties](https://github.com/glerny/Finnee2016/wiki/Trace:-Data-and-properties)  
&nbsp;&nbsp;[2.6. Trace: Methods](https://github.com/glerny/Finnee2016/wiki/Extracting-profile-or-spectrum)  

[***3. Correcting a Dataset***](https://github.com/glerny/Finnee2016/wiki/Peak-picking-and-figures-of-merit)  

&nbsp;&nbsp; [3.1. Alignining MS scans to a common axis](https://github.com/glerny/Finnee2016/wiki/Alignining-MS-scans-to-a-common axis)  
&nbsp;&nbsp;[3.2. Savitzky-Golay filtering](https://github.com/glerny/Finnee2016/wiki/Savitzky-Golay-filtering)  
&nbsp;&nbsp;[3.3. Baseline correction](https://github.com/glerny/Finnee2016/wiki/Baseline-correction)   
&nbsp;&nbsp;[3.4. Background noise removal](https://github.com/glerny/Finnee2016/wiki/Background-noise-removal)   
&nbsp;&nbsp;[3.5. Centroid algorithms](https://github.com/glerny/Finnee2016/wiki/Centroid-algorithms)   

[***4. Mining for features, using replicates and peak matching***](https://github.com/glerny/Finnee2016/wiki/Peak-picking-and-figures-of-merit)  

[***5. Tutorials***](https://github.com/glerny/Finnee2016/wiki/Basic-operation-with-Dataset)  
&nbsp;&nbsp;[5.1. Series of targeted extracted ions profiles](https://github.com/glerny/Finnee2016/wiki/Filtering)  
&nbsp;&nbsp;[5.2. Testing with new representation](https://github.com/glerny/Finnee2016/wiki/Baseline-and_noise-correction)  


***
**Up&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Home](https://github.com/glerny/Finnee2016/wiki)  
**Next&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Where to start?](https://github.com/glerny/Finnee2016/wiki/Where-to-start%3F)  
**Previous:**  [Home](https://github.com/glerny/Finnee2016/wiki)  
***