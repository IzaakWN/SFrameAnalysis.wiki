RecoilCorrector.cxx contains two classes: RecoilCorrector and RecoilCorrectorTool.

**RecoilCorrectorTool** is implemented to be accessible from the SFrame. For each data files (for PF MET, MVA MET, ... ), you should add an instance object from the **RecoilCorrector** class and a method to call this object.



In this way the code in the main script can be kept shorter since you only need to define one RecoilCorrectorTool instance.