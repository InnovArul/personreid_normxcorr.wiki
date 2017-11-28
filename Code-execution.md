To execute a particular file (`doall.lua`,`doallTest.lua`), first `cd` to the folder `./src` folder.

#### Training

After making sure that the [preprocessing](https://github.com/InnovArul/personreid_normxcorr/wiki/Preprocessing-steps) of the data is done correctly and setting all the [options](https://github.com/InnovArul/personreid_normxcorr/wiki/Training-and-Testing-options#for-training) accordingly, execute the file `doall.lua` as,

```sh
th doall.lua
```
The trained model(s) will be stored (after every epoch) in the folder './scratch'. 

#### Testing

After setting the [options](https://github.com/InnovArul/personreid_normxcorr/wiki/Training-and-Testing-options#for-testing) for test in 'doallTest.lua' file, execute it as,

```sh
th doallTest.lua
```
