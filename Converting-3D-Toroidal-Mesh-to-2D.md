## Overview
In order to better visualize heat flux data, we needed to visualize it in a different way. 

<img src="https://user-images.githubusercontent.com/86630672/171077881-a008b150-7c19-4d95-886e-962252a57227.png" height="300"/>
<img src="https://user-images.githubusercontent.com/86630672/171077897-b064c080-4472-4cf5-84bf-03c6e7bab6fc.png" height="300"/>

With a 3D toroidal figure (left), we had to look from many different angles to get a good idea of what was happening over the entire figure. By unwrapping the tori, we were able to get a graph of uniform triangular facets that depended only on the &Phi; and &theta; coordinates (right).

To complete this "unwrapping" we needed to modify our [toroidal_mesh](https://github.com/WillT22/EOSDD/blob/7130d38a5aa607517fde6fdd394c530e254f42b2/Matlab/toroidal_mesh/toroidal_mesh.m) function into a 2D equivalent using only &Phi; and &theta;. In [plot_2d](https://github.com/WillT22/EOSDD/blob/7130d38a5aa607517fde6fdd394c530e254f42b2/Matlab/2d_analysis/plot_2d.m), we utilize the same initialization process as in 3D, but used &Phi; and &theta; as the vertex coordinates instead of the usual Cartesian coordinates. We then connect the vertices into faces using a modified algorithm that needs not account for connecting the first and last rows and columns of triangles. 

Also unlike the [toroidal_mesh](https://github.com/WillT22/EOSDD/blob/7130d38a5aa607517fde6fdd394c530e254f42b2/Matlab/toroidal_mesh/toroidal_mesh.m) function, we included graphing capabilities in the [plot_2d](https://github.com/WillT22/EOSDD/blob/7130d38a5aa607517fde6fdd394c530e254f42b2/Matlab/2d_analysis/plot_2d.m) code. This graphing capability has a few options:

0. Plots 2D grid with hit points as red dots (left)
1. Plots 2D grid with color mapping of heat flux (right)
2. Plots 2D grid with color mapping of heat flux for a specific sample

<img src="https://user-images.githubusercontent.com/86630672/171080348-911d4eb9-b74f-42ae-b242-f41f8960f16c.png" height="300"/>
<img src="https://user-images.githubusercontent.com/86630672/171079903-b4e08f66-fff5-4a04-b782-a47254755bad.png" height="300"/>

To use the [plot_2d](https://github.com/WillT22/EOSDD/blob/7130d38a5aa607517fde6fdd394c530e254f42b2/Matlab/2d_analysis/plot_2d.m) function, we created a script called [plot_2d_setup.m](https://github.com/WillT22/EOSDD/blob/7130d38a5aa607517fde6fdd394c530e254f42b2/Matlab/2d_analysis/plot_2d_setup.m) which initializes and executes every step necessary for the function to work. The script imports hit point (heat flux) data from h5 files, ensures all &Phi; coordinates are within the bounds of 0 and 2&pi;, imports &theta; coordinates found from the [theta_coordinate.py](https://github.com/WillT22/EOSDD/blob/2601eaccd7dbef2696dfbf631bbd6c80bfbf1de0/Python/theta_coordinate.py) function, and executes two examples of [plot_2d](https://github.com/WillT22/EOSDD/blob/7130d38a5aa607517fde6fdd394c530e254f42b2/Matlab/2d_analysis/plot_2d.m).

