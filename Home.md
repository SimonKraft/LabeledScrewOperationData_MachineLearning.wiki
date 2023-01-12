Welcome to the LabeledScrewOperationData_MachineLearning wiki!

This repo contains data from different screwing operation types from an industrial-grade screwing robot. The data was collected as a part of a project at Aalborg University. 

The different screwing operations and labels present in the dataset are:
Normal screwing (N),
Over tightening (O),
Under tightening (U),
Misaligned screwing (MA),
Misaligned under tightening (MU),
Missing screw (M),
Lost screw (L),
No air (NA)

These are all ground truth labels, as every screwing operation has been inspected to assure they have the correct label. The label is connected to the folder name, and not the file name. The file name contains only backtracing information.

For every operation, 5 types of data are recorded as a function of time. Torque, current, depth, angle, and RPM. 

Feel free to use this data to practice machine learning, as that is its original purpose (do remember to reference this repo though).

The repo also contains code for a program that was developed to help the data collection/backtracing/labeling process of the project. The program has a password screen with the password "123".
 