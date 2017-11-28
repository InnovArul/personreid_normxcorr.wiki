## Normalized Cross Correlation 

![](https://github.com/InnovArul/personreid_normxcorr/blob/master/docs/pics/ncc.png)

Each 5x5 neighbourhood of a pixel at (X, Y) from the top-branch feature map is cross-correlated with 5x5 neighbourhood of every pixel located in search space of ([X-2, X+2] , [1, 12]) from the bottom-branch feature map. Hence, we get 5x12 = 60 feature match values for the pixel at (X, Y).

## Cross Input Neighborhood

![](https://github.com/InnovArul/personreid_normxcorr/blob/master/docs/pics/cin.png)

Each pixel at (X, Y) from the top-branch feature map is subtracted with 5x5 neighbourhood of the pixel located at (X, Y) from the bottom-branch feature map. Hence, we get 25 feature match values for the pixel at (X, Y).