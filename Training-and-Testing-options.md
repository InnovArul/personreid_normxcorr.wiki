
## Options

### For Training

The options used during training are available in the file "src/opts.lua"

#### 1. Change the dataset for training

```lua
opt.dataset = 'cuhk03'; -- cuhk03  |  others
opt.dataType = 'detected' -- labeled | detected | ''
--------------
opt.datasetname = 'cuhk03' -- cuhk03 | cuhk01_test100 | cuhk01_test486 | qmulgrid
```
The options `opt.dataset` and `opt.dataType` should be changed carefully according to the dataset. 
##### for CUHK03
```lua
opt.dataset = 'cuhk03'; -- cuhk03
opt.dataType = 'detected' -- labeled | detected
--------------
opt.datasetname = 'cuhk03'
```
##### for CUHK01 (test-100 & test-486), QMULGRID
```lua
opt.dataset = 'others';
opt.dataType = ''
--------------
opt.datasetname = 'cuhk01_test100' -- cuhk01_test100 | cuhk01_test486 | qmulgrid
```

#### 2. Change the model type
```lua
opt.modelType = 'normxcorr' -- normxcorr | cin+normxcorr
```
#### 3. Change the Number of GPUs for training
```lua
opt.GPU = 1  -- default GPU to hold the original copy of model
opt.nGPUs = 3 -- the total number of GPUs to be used during training 
```

_The other options should be left as it is (Reason: they are for future use / error handling is not proper for them)_. 

### For Testing
Use the file 'doallTest.lua' for testing the model for any particular trained model.

All you have to do is, to change the options in the file 'doallTest.lua'. Note that, 'doallTest.lua' file does not depend on 'opts.lua'.

#### Dataset options

```lua
opt.dataset = 'cuhk03'; -- cuhk03  |  others
opt.datasetname = 'cuhk03'  -- cuhk03 | cuhk01_test100  | cuhk01_test486   | qmulgrid
opt.datapath = '../datasets/' .. opt.datasetname .. '/' 
opt.dataType = 'detected' 
```
The meaning of these options is as same as the training options mentioned above. As per these options, the data will be read from appropriate 
dataset directory, tests will be carried out for 10 times and average CMC (Cumulative Matching Characteristics) will be calculated at the end of the tests.

#### Model path specification

```lua
MODEL_PATH = '<absolute/relative path>' -- exact path of the model
```
The test log will be created in the same path of the model.

_The other options should be left as it is (Reason: they are for future use / error handling is not proper for them)_. 
