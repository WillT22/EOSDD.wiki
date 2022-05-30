## Overview
FIELDLINES uses toroidal coordinates to calculate the hit point positions one the provided boundary surface. These coordinates are then converted and outputted as Cartesian and cylindrical coordinates, but the original toroidal coordinate data is not saved. Through the cylindrical coordinate outputs, we have access to the R, &Phi;, and Z toroidal coordinates, but not the &theta; coordinate. In order to transform the 3D toroidal surfaces into 2D planes for statistical analysis, we must recover the original &theta; toroidal coordinates as closely as possible. This can be most effectively done utilizing the [least squares method](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.least_squares.html) which can be found as a function in the SciPy package for Python. In this section, we talk through the least squares method used including showing the residual functions used, the calculated Jacobian functions, and approximate starting points used to optimize the method in Python script [theta_coordinate.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/theta_coordinate.py).

## Importing Data
Much data is needed to approximate &theta; through the least squares method. The existing toroidal coordinates output by FIELDLINES (R, &Phi;, and Z) are all used as well as boundary surface data created as detailed in the [Creating a Toroidal Mesh](https://github.com/WillT22/EOSDD/wiki/Creating-a-Toroidal-Mesh) section of this wiki. 

To import hitpoint data, we first need to import the FIELDLINES h5 type output files into a readable format for Python. This is done using the [h5py package](https://www.h5py.org/) as demonstrated in [hitpoints.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/hitpoints.py). Next, we need to extract the existing toroidal coordinates from these files into data arrays and then ensure that every &Phi; is between 0 and 2&pi;. These steps are taken in the [hitpoint_data.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/hitpoint_data.py) script.

Necessary boundary surface data (also known as vessel data when running FIELDLINES) can be imported into data arrays using the [nescin_read.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/nescin_read.py) code.

## Least Squares Residuals
The least squares method serves to find the closest fit for a set of data points by minimizing the sum of the offsets from the given curve. In this case specifically, we are minimizing the sum of the hit point R and Z coordinate offsets from the plasma-conforming boundary surface. This is shown in the overarching equation 

<img src="https://user-images.githubusercontent.com/86630672/171059890-f01f999c-d22f-4331-9c94-69d0d537d11f.png" height="40"/>

where _&chi;<sup>2</sup>_ is the variable minimized, _s_ denotes coordinates on the boundary surface, and _h_ denotes coordinates of the hit points. The coordinates for the boundary surface, R<sub>s</sub> and Z<sub>s</sub>, are both dependent on &Phi; and &theta;. The &Phi; coordinate is imported from the hit point data while the &theta; coordinate is what we are searching for with this method. The functions R<sub>s</sub>(&theta;,&Phi;) and Z<sub>s</sub>(&theta;,&Phi;) are found using a Fourier series described in the section [Creating Faceted Surfaces](https://github.com/WillT22/EOSDD/wiki/Creating-a-Toroidal-Mesh#creating-faceted-surfaces) and printed here for your convenience.

<img src="https://user-images.githubusercontent.com/86630672/171060168-3b87c20d-1957-4c4f-a26e-7a4150dfc9d0.png" height="105"/>

Here, m and n are the poloidal and toroidal mode numbers respectively, M and N are the total numbers of poloidal and toroidal modes in the series respectively, r<sub>mn</sub> is the radial component of a mode, z<sub>mn</sub> is the z component of a mode, s is the sign convention (taken to be s = 1 here), and p is the number of periods (taken to be p = 3 for the NCSX example). Hence the redisual functions for R and Z come out to be

<img src="https://user-images.githubusercontent.com/86630672/171060541-fc72475d-0bee-4fb7-b01c-407f4db5bc85.png" height="85"/>

## Least Squares Jacobian
The SciPy version of the least squares function is built so that the user may input functions to find the partial derivatives of each residual function with respect to the variable that is being solved in order to increase the efficiency of the method. These functions effectively serve to solve a Jacobian matrix for the residuals. We start by taking the partial derivative of the R residual funciton with respect to &theta;.

<img src="https://user-images.githubusercontent.com/86630672/171061121-1db8bbc4-2431-4742-8ae7-dfbe4d6470ee.png" height="200"/>

Now, we take the partial derivative of the Z residual function with respect to &theta;.

<img src="https://user-images.githubusercontent.com/86630672/171061131-d013d252-0499-4944-a165-d4641260a838.png" height="200"/>

## Approximating &theta; with Arctangent
To increase the effeciency of the least squares method further, we can provide starting locations close to where we think the minimization point will be. In our case, we can use the arctangent function for this purpose. The arctangent function solves perfectly for perfect circles or simple tori that do not have multiple &theta; coordinates for each point. This, however, does not work for our boundary surface since it tends to fold over itself and create multiple &theta;s for each point if &theta; is taken in a traditional circular sense. We created the script
[theta_approx.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/theta_approx.py) to approximate &theta; using the arctangent method. Approximating &theta; in this way takes hit point coordinate data for R<sub>h</sub> and Z<sub>h</sub> as well as the major radius R<sub>0</sub> which is found in the first line of Fourier data in a given nescin file and follows the equation:

 <img src="https://user-images.githubusercontent.com/86630672/171062993-13bf9b78-23fe-47d5-8f75-605a9494d3cd.png" height="70"/>

## Approximating &theta; with the Least Squares Method
Combining the residual functions, Jacobian functions, and theta approximation along with the hit point and surface data, we can finally utilize the least squares method to approximate &theta; as closely as possible. We do this in the [theta_coordinate.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/theta_coordinate.py) function which places every piece we talked about throughout this page into a singular function. This function imports vessel data and hit point data first. It then has the capability of accessing a data file of approximate thetas found using the arctan function, or it can calculate them using the [theta_approx.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/theta_approx.py) script. The function takes all input data and runs the least squares function on the _&chi;<sup>2</sup>_ (which uses the residual equations) and the Jacobian matrix (found from the partial derivative equations) to find the closest &theta;. It outputs the results to a data file.