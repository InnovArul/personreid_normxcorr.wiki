
## Normalized Cross Correlation 

![](https://github.com/InnovArul/personreid_normxcorr/blob/master/docs/pics/ncc.png)

Each 5x5 neighbourhood of a pixel at (i, j) from the top-branch feature map is cross-correlated with 5x5 neighbourhood of every pixel located in search space of ([i-2, i+2] , [1, 12]) from the bottom-branch feature map. Hence, we get 5x12 = 60 feature match values for the pixel at (i, j). Sufficient (2-pixel) zero-padding is done for the boundary pixels to get 5x5 neighborhood.

## Cross Input Neighborhood

![](https://github.com/InnovArul/personreid_normxcorr/blob/master/docs/pics/cin.png)

Each pixel at (i, j) from the top-branch feature map is subtracted from every pixel value of 5x5 neighbourhood of the pixel located at (i, j) from the bottom-branch feature map. Hence, we get 25 feature match values for the pixel at (i, j).