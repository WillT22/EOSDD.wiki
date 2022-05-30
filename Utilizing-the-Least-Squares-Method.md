## Overview
FIELDLINES uses toroidal coordinates to calculate the hit point positions one the provided boundary surface. These coordinates are then converted and outputted as Cartesian and cylindrical coordinates, but the original toroidal coordinate data is not saved. Through the cylindrical coordinate outputs, we have access to the R, &Phi;, and Z toroidal coordinates, but not the &Theta; coordinate. In order to transform the 3D toroidal surfaces into 2D planes for statistical analysis, we must recover the original &Theta; toroidal coordinates as closely as possible. This can be most effectively done utilizing the [least squares method](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.least_squares.html) which can be found as a function in Python. In this section, we talk through the least squares method used including showing the residuals used, the calculated Jacobean, and approximate starting points used to optimize the method in Python script [theta_coordinate.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/theta_coordinate.py).

## Importing Data
Much data is needed to approximate &Theta; through the least squares method. The existing toroidal coordinates output by FIELDLINES (R, &Phi;, and Z) are all used as well as boundary surface data created as detailed in the [Creating a Toroidal Mesh](https://github.com/WillT22/EOSDD/wiki/Creating-a-Toroidal-Mesh) section of this wiki. 

To import hitpoint data, we first need to import the FIELDLINES h5 type output files into a readable format for Python. This is done using the [h5py package](https://www.h5py.org/) as demonstrated in [hitpoints.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/hitpoints.py). Next, we need to extract the existing toroidal coordinates from these files into data arrays and then ensure that every &Phi; is between 0 and 2&pi;. These steps are taken in the [hitpoint_data.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/hitpoint_data.py) script.

Necessary boundary surface data (also known as vessel data when running FIELDLINES) can be imported into data arrays using the [nescin_read.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/nescin_read.py) code.

## Least Squares Residuals


## Approximating Theta with Arctangent
[theta_approx.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/theta_approx.py)

## Approximating Theta with the Least Squares Method
[theta_coordinate.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/theta_coordinate.py)