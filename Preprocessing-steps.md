The data-preprocessing scripts are written mainly using Lua (torch), Matlab.
###CUHK03 (labeled & detected)

`cd` to the folder `datasets/cuhk03`

Follow the steps below:

1. Download the CUHK03 dataset after filling out a google form available in [Rui Zhao's Homepage](http://www.ee.cuhk.edu.hk/~rzhao/)
2. Place the file (cuhk-03.mat) in the folder ./datasets/cuhk03
3. Execute the script "execute-all.sh"

If everything goes well, there will be 4 folders (**"labeled", "labeled_testsets", "detected", "detected_testsets"**) available in "datasets/cuhk03" folder.

### CUHK01 Test100

`cd` to the folder `datasets/cuhk01_test100`

Follow the steps below:

1. Refer to [this page](http://www.ee.cuhk.edu.hk/~xgwang/CUHK_identification.html) to get the CAMPUS person re-id dataset
2. Extract the zip file (CAMPUS.zip) in the folder ./datasets/cuhk01_test100 (now, this folder should contain a folder named 'campus')
3. Execute the script "execute-all.sh"

If everything goes well, there will be 2 folders (**"train", "test"**) available in "datasets/cuhk01_test100" folder.

### CUHK01 Test486

`cd` to the folder `datasets/cuhk01_test486`

Follow the steps below:

1. Refer to [this page](http://www.ee.cuhk.edu.hk/~xgwang/CUHK_identification.html) to get the CAMPUS person re-id dataset
2. Extract the zip file (CAMPUS.zip) in the folder ./datasets/cuhk01_test486 (now, this folder should contain a folder named 'campus')
3. Execute the script "execute-all.sh"

If everything goes well, there will be 2 folders (**"train", "test"**) available in "datasets/cuhk01_test486" folder.

### QMULGRID

`cd` to the folder `datasets/qmulgrid`

Follow the steps below:

1. Download the QMULGRID dataset from [here](http://personal.ie.cuhk.edu.hk/~ccloy/downloads_qmul_underground_reid.html)
2. Extract the zip file (underground_reid.zip) in the folder ./datasets/qmulgrid (now, this folder should contain a folder named 'underground_reid')
3. Execute the script "execute-all.sh"

If everything goes well, there will be 3 folders (**"train", "test", "additionalgallery"**) available in "datasets/qmulgrid" folder.
