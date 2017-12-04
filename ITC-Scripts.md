The "ITCScripts" folder contains Matlab scripts used to calculate k-values for analysis from the raw ITC data used in this study.

### fitItcModel_062116.m

This script takes the raw ITC data (answers to 34 questions and reaction times for each question) and calculates k-values from the hyperbolic discounting model.

The fitItcModel_062116.m script calls on the following two scripts:
### importingItcData.m 
to import raw ITC data. In the raw ITC data 1=chose immediate option and 2=chose delayed option. This coding is changed in the fitItcModel_062116.m script to 0 and 1 to match the format necessary for running the hyperbolic model.

### ITCScreenAnalysis_mp.m
This script fits the hyperbolic discounting model. It loads a separate Matlab file with the specific amounts and delays for all 34 questions in ITC task (data not given). In addition, the ITCScreenAnalysis_mp.m script calls on
### logisticGLMFitAug16.m

to fit a multinomial logistic regression predicting subject responses from objective variables such as later amount, delay, and their interactions. Output from the logistic regression model is used for ITC quality assurance purposes, as described in manuscript. In particular, we use the Tjur coefficient of determination ('tjur' in output) as a quality assurance measure of fit, and exclude subjects who have a value of <.2.

