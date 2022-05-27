## Overview

This page refers to the codes found in [EOSDD/Matlab/toroidal_mesh/](https://github.com/WillT22/EOSDD/tree/main/Matlab/toroidal_mesh). The toroidal mesh section of code covers the following:
1. [Importation and use of data from nescin files found using the BNORM function of STELLOPT](#importing-nescin-files)
2. [Implementation of functions to find form-fitting tori for the last closed flux surface as found in nescin file](#creating-faceted-tori)
4. [Determination of area for each facet of a given torus](#toroidal-facet-area)
3. [Graphing previously found data for faceted tori](#graphing-faceted-surfaces)
5. [Interchanging mesh data from Matlab data types to .dat files and back](#data-type-conversion)

The primary functions I used in this section are the [toroidal_mesh](https://github.com/WillT22/EOSDD/blob/32bbb8bbe875cb1d17544dc736bdfe437cc913ea/Matlab/toroidal_mesh/toroidal_mesh.m) function which creates complex toroidal meshes and the [toroidal_graph](https://github.com/WillT22/EOSDD/blob/main/Matlab/toroidal_mesh/toroidal_graph.m) function which allows visualization of vertex-face data.

## Importing Nescin Files 
Data from nescin files is the foundation of creating a plasma-conforming surface a specified distance away from the edge of the last closed flux surface as found in FIELDLINES. To read nescin files, we created a [read_nescin](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Matlab/toroidal_mesh/read_nescin.m) function to extract necessary data into an array for use in Fourier series when creating plasma-conforming surfaces. This file-reading code is implemented in the [toroidal_mesh](https://github.com/WillT22/EOSDD/blob/32bbb8bbe875cb1d17544dc736bdfe437cc913ea/Matlab/toroidal_mesh/toroidal_mesh.m) function.

## Creating Faceted Surfaces
In creating a simple torus, the function [torus_vd](https://github.com/WillT22/EOSDD/blob/32bbb8bbe875cb1d17544dc736bdfe437cc913ea/Matlab/toroidal_mesh/torus_vd.m) contains the method for finding the vertex and face data with the end result shown below.

<img src="https://user-images.githubusercontent.com/86630672/170792674-bd9a71bb-4bc5-4220-86ee-0089946fb190.png" alt="drawing" height="250"/>  <img src="https://user-images.githubusercontent.com/86630672/170792670-6162fc59-bd17-4494-acb9-8d2f0d10ca29.png" alt="drawing" height="250"/>

The function takes four possible inputs but can also run with default options. These inputs are:
* R: the major radius of the torus
* r: the minor radius of the torus
* p: the number of toroidal segments
* t: the number of poloidal segments

The toroidal and poloidal angles are found from the number of segments taken in the toroidal and poloidal direction, respectively. The angles are then used with the radial components to convert the data from toroidal to Cartesian coordinates. To connect the vertices into faces, we numbered the vertices and created an algorithm that connects local vertices into a system of triangular facets. While this algorithm has a simple component applying to most of the torus, it grows in complexity when connecting the first and last vertices in each column and row. 

This simple program can be modified to create a toroidal figure with every facet having a similar distance from the last closed flux surface of the bulk plasma simulated. The distance between the figure and the flux surface is dependent on the nescin file and thus the computation run through the BNORM function. This modification was done in full to create the [toroidal_mesh](https://github.com/WillT22/EOSDD/blob/32bbb8bbe875cb1d17544dc736bdfe437cc913ea/Matlab/toroidal_mesh/toroidal_mesh.m) function which holds an identical triangular face creation algorithm to the simple case. Because the complex function uses nescin data, finding vertex coordinates in cylindrical coordinates uses Fourier functions:

<img src="https://user-images.githubusercontent.com/86630672/170794972-ea970acb-ab1e-4aee-b6c7-375f664f9d1d.png" alt="drawing" height="150"/>

where m and n are the poloidal and toroidal mode numbers respectively, M and N are the total numbers of poloidal and toroidal modes in the series respectively, r<sub>mn</sub> is the radial component of a mode, z<sub>mn</sub> is the z component of a mode, s is the sign convention (taken to be s = 1 here), and p is the number of periods (taken to be p = 3 for the NCSX example). The cylindrical vertex coordinates can then be converted to Cartesian coordinates with ease, thus outputting the required data for the complex tori.

<img src="https://user-images.githubusercontent.com/86630672/170792661-d1fb62b4-029b-4a89-950b-94f94787ee82.png" alt="drawing" height="250"/>
<img src="https://user-images.githubusercontent.com/86630672/170792651-dae5e2b2-21d2-44cd-9990-7bab8b2f03d7.png" alt="drawing" height="250"/>

## Toroidal Facet Area
Within the simple and complex functions for creating faceted toroidal surfaces, there is a component that finds the area of each triangular facet in the mesh. The area of the triangular facet is subject to change based on its location on the surface. The area finding algorithm uses the simple equation for the area of a triangle for any triangle, with an example triangle given below.

<img src="https://user-images.githubusercontent.com/86630672/170796562-66ac7ae9-421a-4bbd-9b95-2b41fa69a78a.png" alt="drawing" height="75"/>  
<br/><br/>
<img src="https://user-images.githubusercontent.com/86630672/170797643-79fc8d8c-712f-4437-b11f-59aa004b9a27.png" alt="drawing" height="250"/>

The area algorithm by itself is found in the [tri_area](https://github.com/WillT22/EOSDD/blob/32bbb8bbe875cb1d17544dc736bdfe437cc913ea/Matlab/toroidal_mesh/tri_area.m) function and can be tested using the [area_test.m](https://github.com/WillT22/EOSDD/blob/32bbb8bbe875cb1d17544dc736bdfe437cc913ea/Matlab/toroidal_mesh/area_test.m) code.

## Graphing Faceted Surfaces
The [toroidal_graph](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Matlab/toroidal_mesh/toroidal_graph.m) function has a few options for plotting created plasma-conforming surface data. 

0. function plots only surface vertices
1. function plots entire surface using a patch method (this is the default option)
2. function plots surface between two given angles (angles can only be changed in this function at this time)
3. function plots lower half only of surface

With these options, we can view hit points on a provided surface, view the surface from any angle or location, and view segments of the surface to get an idea of plasma symmetry. Examples of this are shown below.

<img src="https://user-images.githubusercontent.com/86630672/170800639-55c41adc-eeaa-4071-9640-fa93b32676d9.png" alt="drawing" height="250"/>  
<br/><br/>
<img src="https://user-images.githubusercontent.com/86630672/170800645-d9cebb46-68e3-4bd4-baae-47dbe941ddb7.png" alt="drawing" height="250"/>
<img src="https://user-images.githubusercontent.com/86630672/170800632-44919e49-1510-479d-98d1-73eee1fd695f.png" alt="drawing" height="250"/>

## Data Type Conversion
Data outputted by the [toroidal_mesh](https://github.com/WillT22/EOSDD/blob/32bbb8bbe875cb1d17544dc736bdfe437cc913ea/Matlab/toroidal_mesh/toroidal_mesh.m) function is only readable by Matlab in the structure format in which it exists. To save the surface data as a .dat file for use in FIELDLINES runs, we created the [toroidal_data](https://github.com/WillT22/EOSDD/blob/32bbb8bbe875cb1d17544dc736bdfe437cc913ea/Matlab/toroidal_mesh/toroidal_data.m) function. To import surface data from a created file back into Matlab, we created the [toroidal_vd_read](https://github.com/WillT22/EOSDD/blob/32bbb8bbe875cb1d17544dc736bdfe437cc913ea/Matlab/toroidal_mesh/toroidal_vd_read.m) code.
