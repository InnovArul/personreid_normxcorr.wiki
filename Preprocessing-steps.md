The preprocessing steps mainly consists of 4 steps:

1. Extracting the images from custom bundle (if any)
2. Put the images of corresponding identities into Folders 
3. Split into Train and Test data
4. Augment Training data

###1. Extracting the images from custom bundle (if any)

This step is only applicable for CUHK03 dataset, as it comes in a matlab (.mat) file format. Use the script available in data/cuhk03/