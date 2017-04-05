Finnee can either be download from a particular release or by interfacing Matlab with the Finnee2016 GitHub repository.

# From releases

Releases are usually made upon publication of a manuscript. They are a snapshot of the toolbox at a particular date. We assigned a DOI to each version using [Zenodo](https://zenodo.org/features) to facilitate citations. 

The following releases have been made:

## Finnee
### [v3.1](https://github.com/glerny/finnee/releases/tag/3.1): Final version of the Finnee toolbox.

**Linked to the following manuscript(s):**  
&nbsp;&nbsp;&nbsp;- Erny, G.L, Acunha, T., Simó, C., Cifuentes, A., Alves, A. Finnee—A Matlab toolbox for separation techniques hyphenated high-resolution mass spectrometry dataset, Chemometrics and Intelligent Laboratory Systems 155 (2016) 138-144; [doi: 10.1016/j.chemolab.2016.04.013](http://www.sciencedirect.com/science/article/pii/S0169743916300971).  
&nbsp;&nbsp;&nbsp;- Erny, G.L, Acunha, T., Simó, C., Cifuentes, A., Alves, A. Algorithm for comprehensive analysis of datasets from hyphenated high-resolution mass spectrometric techniques using single ion profiles and cluster analysis, Journal of Chromatography A,1429 (2016) 134-141; [doi: 10.1016/j.chroma.2015.12.005](http://www.sciencedirect.com/science/article/pii/S0021967315017550)

## Finnee2016  
### [v0.3/alpha](https://github.com/glerny/Finnee2016/releases)

**Linked to the following manuscript:**  
&nbsp;&nbsp;&nbsp;- Erny, G.L, Acunha, T., Simó, C., Cifuentes, A., Alves, A. Background correction in separation techniques hyphenated to high-resolution mass spectrometry – Thorough correction with mass spectrometry scans recorded as profile spectra, Journal of Chromatography A, Volume 1492, 7 April 2017, Pages 98–105; [doi: 10.1016/j.chroma.2017.02.052](http://www.sciencedirect.com/science/article/pii/S0021967317303114).

### [v1.0/alpha](https://github.com/glerny/Finnee2016/tree/v1.0/alpha)
Include pure ion profiles (PIP), centergram and clusters plot

# Using GitHub
GitHub is a software repository that allows collaborative work as well as source control. Since Matlab 2014a, GitHub repositories are accessible by the Matlab environment. [How to](http://www.mathworks.com/help/matlab/matlab_prog/retrieve-from-git-repository.html) "Clone a remote Git™ repository to retrieve repository files.

1. Right-click in the white space (any blank area) in the Current Folder browser, and select Source Control>Manage Files.
2. In the Manage Files Using Source Control dialogue box, choose Git from the Source control integration list.
3. Click Change to browse for and validate the repository path. (If you know your repository location, you can paste it into the Repository Path box and proceed to step 7.)
4. In the Select a Repository dialogue box, specify the repository path by entering the path in the box, using the list of new repositories, or by using the Browse to a Git repository on disk button. The Path to Finnee2016 is https://github.com/glerny/Finnee2016.git
[[https://github.com/glerny/img4wiki/blob/master/0101/path2finnee.gif|alt=path2finnee]]
5. Click Validate to check the repository path.
If the path is invalid, check it against your source control repository browser.
6. If you see an authentication dialogue box for your repository, enter login information to continue.
7. When you have finished specifying the path you want to retrieve, click OK.
8. In the Manage Files Using Source Control dialogue box, select the sandbox folder where you want to put the retrieved files, and click Retrieve."

It is also possible to download all the files from git [here](https://github.com/glerny/Finnee2016/)  

1. Select Clone or download  
2. Select Download Zip  
3. Extract all in the folder of destination  

#  Add to Matlab path
When using Matlab, specific functions are called from the command window. However Matlab will only look for functions that are in its search path, Folder and functions after downloading Finnee2016 need to be added to this search path. With Matlab running, you can add a folder (and subfolder) on the search path either by  

**The Set Path dialogue box (permanent until removed)**  
1.	On the Home tab, in the Environment section, click Set Path. The Set Path dialogue box appears.  
2.	Use the Set Path dialogue box to modify the search path.  
3.	Apply or cancel the search path changes:  


**Using the Current Folder panel (Only until the next session)**  
1.	Click on the browse for folder icon to navigate to the parent folder of the folder you want to add

[[https://github.com/glerny/img4wiki/blob/master/0101/add2path1.gif|alt= add2path1]]  

2.	Right click on the target folder  
3.	Select add to path|Selected Folders and Subfolders  

[[https://github.com/glerny/img4wiki/blob/master/0101/add2path2.gif|alt= add2path2]]  



***
**Up&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Where to start?](https://github.com/glerny/Finnee2016/wiki/Where-to-start%3F)  
**Next&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [mzML files](https://github.com/glerny/Finnee2016/wiki/mzML-files)  
**Previous&nbsp;&nbsp;&nbsp;:** [Where to start?](https://github.com/glerny/Finnee2016/wiki/Where-to-start%3F)  
***

