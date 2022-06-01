## Overview

Finally, with data gathered from FIELDLINES, the newly approximated &theta; coordinate found using the [least squares method]((https://github.com/WillT22/EOSDD/wiki/Utilizing-the-Least-Squares-Method)), and boundary surface data, we were able to analyze the heat flux on a boundary surface. We created the function [variability](https://github.com/WillT22/EOSDD/blob/5fab958445dff3e3fd23f6c04284779e7f2a76ec/Matlab/2d_analysis/variability.m) for this purpose. This function takes input data and computes the heat flux, error, and variance of samples of this data for each triangular facet created by the vessel data. The function accepts user input for the number of samples and the percentage of the total data set selected for each sample. This sample selection is a randomized process that allows the input of a randomization stream for replication purposes. If no number of samples or sample size in input, the function calculates the heat flux of data for each triangular facet over the entire data set. With those inputs, the function also calculates the heat flux, error, and variance for each triangular facet of the selected samples and sample sizes.

## Importing Data
The [variability](https://github.com/WillT22/EOSDD/blob/5fab958445dff3e3fd23f6c04284779e7f2a76ec/Matlab/2d_analysis/variability.m) function requires three sources of data to work; FIELDLINES hit point data, &theta; coordinate data approximated by the [theta_coordinate.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/theta_coordinate.py) Python script, and boundary surface data found using the [toroidal_mesh](https://github.com/WillT22/EOSDD/blob/32bbb8bbe875cb1d17544dc736bdfe437cc913ea/Matlab/toroidal_mesh/toroidal_mesh.m) function. These codes are detailed in other sections of this wiki. With this data, we create a 2D mesh grid identical to that created in the [plot_2d](https://github.com/WillT22/EOSDD/blob/7130d38a5aa607517fde6fdd394c530e254f42b2/Matlab/2d_analysis/plot_2d.m) function. We then extract the necessary &Phi; and &theta; data and reshape the matrices into a usable form and ensure that &Phi; is between 0 and 2&pi;. 

## Assigning Hit Points to a Triangle

Next, we use an algorithm to assign each hit point to a triangle in the mesh grid. An example mesh grid is given below.

<img src="https://user-images.githubusercontent.com/86630672/171296312-b00af139-d402-44bc-933e-c5c19f4a5f06.png" height="400"/>


We scale the coordinate data, which is set from 0 to 2&pi;*10<sup>3</sup> to be within the scale of 1 to 181 for the &Phi; angle and 1 to 91 for the &theta; angle as Matlab starts indexing at 1. These are refered to as &Phi;<sub>scale</sub> and &theta;<sub>scale</sub> in the function. This allows us to determine which rectangular combination of two triangles the point fits in within the grid. The scale index the point is assigned to is the lower bound of the scaled coordinates, a whole number. This is refered to as &Phi;<sub>assign</sub> and &theta;<sub>assign</sub>. Now, to determine if the point belongs to the upper or lower triangle, we use an algorithm to determine if the point is the point is below the diagonal division of the rectangle or above or on that division with the point belonging to the lower and upper triangles respectively. To be assigned the lower lefthand triangle, the inequality 

<img src="https://user-images.githubusercontent.com/86630672/171291667-07a8a408-03b1-4c86-a21c-11f98efbdbbf.png" height="40"/>

must be satisfied. To be assigned the upper righthand triangle, the inequality changes to

<img src="https://user-images.githubusercontent.com/86630672/171291669-34e72fc4-7429-46ed-8cd4-09587ac66d85.png" height="40"/>

For these inequalites, if the hit point belongs to the lower left triangle, we represent that as a 0 in the array H<sub>assign</sub>. For the upper right triangle, we represent that as a 1 in the array. The index of the triangle _i_ to which the hit point belongs is then found by the equation

<img src="https://user-images.githubusercontent.com/86630672/171297201-2438fe1d-519c-4e16-a700-9291e1968481.png" height="40"/>

## Heat Flux Density Calculations
To calculate heat flux, we must interpret hit point data in a useful format. Within the same [variability](https://github.com/WillT22/EOSDD/blob/5fab958445dff3e3fd23f6c04284779e7f2a76ec/Matlab/2d_analysis/variability.m) function, we first count the number of hit points in each triangle. We then divide this number by the total number of hit points to find the ratio of hit points per triangle.   Next, we divide the ratio of hit points by the area of each triangle (in square meters) as found in the boundary surface data file to find heat flux density.

For samples, we replicate the same calculations using a random selection of hit points. For each sample we take, we also find the error of each sample, the average error of all samples, the average error for all triangles in a sample, the standard deviation of the error for all triangles, and the variance of every sample. The heat flux density and variance can be plotted using the [plot_2d](https://github.com/WillT22/EOSDD/blob/7130d38a5aa607517fde6fdd394c530e254f42b2/Matlab/2d_analysis/plot_2d.m) function.