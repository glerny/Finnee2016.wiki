The centergram representation is a superposition of the base peak profile (BPP) and a line graph representation of the peak list. The line graph is a Matlab [stem plot](https://www.mathworks.com/help/matlab/ref/stem.html) with the peak centre in the x-axis and peak maximum intensity in the y-axis. The example bellow was obtained using the [CE-TOFMS urine dataset](https://data.mendeley.com/datasets/cb4hv9cp2c/2). The peak list was obtained  after the following transformation
1. myFinnee = myFinnee.filterDataset(1, 'RemoveNoise:5:5:100');  
1. myFinnee = myFinnee.BaselineCorrection(2);  
1. myFinnee = myFinnee.filterDataset(3, 'RemoveNoise:5:5:100');  
1. myFinnee = myFinnee.doCentroid(4, 'LocalMax:2:0');  
1. myPeakList = PeakList(myFinnee.Datasets{5}, 100, 0.1, 5);

The centergram representation is simply obtained using

> myPeakList.Centergram

![Centergram1](https://github.com/glerny/img4wiki/blob/master/0502/centergram1.gif) 

or after zooming in

![Centergram2](https://github.com/glerny/img4wiki/blob/master/0502/centergram2.gif) 

The superposition of the stem plot with the BPP allows to easily notice coeluting species. Using the Data cursor, individual stem line can be selected allowing to attach to the graph a datatip with key FOMs. A new figure will also pop in with the corresponding PIP.  


![PIP1](https://github.com/glerny/img4wiki/blob/master/0502/PIP1.gif) 

It should be noted, that while some lines should be aligned with maxima in the BPP, this is not always the case. As bellow, if two ions do not significantly differs in their m/z and are not baseline separated they may be concatenated into a single PIP.

![PIP2](https://github.com/glerny/img4wiki/blob/master/0502/PIP2.gif) 

In this particular example, this can be corrected using a smaller deltmz. However, this is not always the case.

> myPeakList = PeakList(myFinnee.Datasets{5}, 100, 0.01, 5);


![Centergram3](https://github.com/glerny/img4wiki/blob/master/0502/centergram3.gif) 

The centergram representation is particularly attractive to detect base peak ions even in very complex mixtures and with an extremely low separation. This is demonstrated bellow with the four lines that are indicated in the previous figure.

![PIPs](https://github.com/glerny/img4wiki/blob/master/0502/PIPs.gif) 

## Reference

1. [Introducing the concept of centergram. A new tool to squeeze data from separation techniques–mass spectrometry couplings](http://www.sciencedirect.com/science/article/pii/S0021967314000569)

***
**Up&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Pure ion profile and peak list](https://github.com/glerny/Finnee2016/wiki/Pure-ion-profile-and-peak-list)  
**Next&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:** [Clusters plot](https://github.com/glerny/Finnee2016/wiki/Clusters-plot)  
**Previous&nbsp;&nbsp;:**  [Pure ion profiles](https://github.com/glerny/Finnee2016/wiki/Pure-ion-profiles)  
***
**Related to:**