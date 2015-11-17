After the ensemble builder application has been used to select several ensembles, it is useful to know how well the classify active and inactive compounds. Performance analysis based on metrics derived from the [ROC curve](https://en.wikipedia.org/wiki/Receiver_operating_characteristic) can be carried out by running the ensemble builder application in the postanalysis mode. The following analysis output is available:

* Tables reporting AUC and ROC enrichment factors along with their associated confidence 95% intervals and maximum values.

* Tables reporting the differences in AUC and ROC enrichment factors, between pairs of ensembles, along with their associate 95% confidence intervals and p-values.  

* PDF files illustrating ROC curves of the input ensembles and their constituent target conformations.

* CSV files that contain for each compound, a rank and status label, an ensemble score, and the corresponding true and false positive fraction values. 