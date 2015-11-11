###Overview
The input to all of the ensemble builder options is a CSV file. An example is shown below

![](https://github.com/rvswift/EB/blob/master/images/input_csv.png)

**id**: A unique alphanumeric compound identifier. Each compound should appear only once in the CSV. If a compound has docking scores that correspond to two or more tautomeric or protonation states, then only one should be retained and incorporated into the CSV file. A convenient way to do this is to retain the lowest docking score.

**status**: The activity of the compound. A "1" denotes an active compound, while a "0" denotes an inactive compound.

**receptor_1, ..., receptor_N**: Compound docking scores to different conformations of the target.

**xtal**: The docking score to the crystal structure. Currently, the **xtal** column is not included in the training process. If you wish to include the crystal structure to be considered, then it needs to be relabeled; e.g. "receptor_11."

###Example Input
