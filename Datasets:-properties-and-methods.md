# Introduction 
Datasets are a collection of MSscans that described the separation and aquisition. The Finnee object can hold many datasets, while the first dataset will be made by the recording of the MS scans as a function time, Finnee allows manipulating the data in order to improve the quality of information. Each transformation will be recorded in a new dataset.

# General Properties
* **.Title** Title of the Trace
* **.FigureTitle** Title to be displayed in the figure Title 
* **.TraceType** Type of trace. The possibilities are _SEP_ - Chromatogram, electropherogram or any separation profile; _CTR_ - MS centroid scan; _PRF_ - MS profile scans; _OTR_ - Other
* **.AxisX** Information about the x-axis (label, unit precision)
* **.AxisY** Information about the y-axis (label, unit precision)
* **.Path2Fin** Path to the Finnee folder if related to one, otherwise empty
* **.AdiParam** Structure that can be used to store any supplementary information.   



***
**Up&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Trace, Dataset and Finnee objects](https://github.com/glerny/Finnee2016/wiki/Trace,-Dataset-and-Finnee-objects)  
**Next&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [ Datasets: properties and methods](https://github.com/glerny/Finnee2016/wiki/Datasets:-properties-and-methods)  
**Previous:** [Trace, Dataset and Finnee objects](https://github.com/glerny/Finnee2016/wiki/Trace,-Dataset-and-Finnee-objects)    
***