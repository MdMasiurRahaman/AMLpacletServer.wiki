A package can be installed using the command **PacletInstall** in Mathematica in the following way:

Download the desired package from the GitHub repository https://github.com/MdMasiurRahaman/AMLpacletServer/tree/master/AMLpaclets and install that using the full path to the downloaded **.paclet** file.

For example, if **_HaneeshPackages-1.0.0.paclet_** was downloaded into the ~/Downloads directory, then evaluate

````````````````````diff
PacletInstall["~/Downloads/HaneeshPackages-1.0.0.paclet"].
````````````````````
The output should be shown as 
````````````````````diff
Paclet["HaneeshPackages","1.0.0",<>].
````````````````````

After installing the paclet use the following command to load the package in Mathematica

````````````````````diff
Needs["HaneeshPackages`"].
````````````````````
To check whether the package is working properly use the following command
````````````````````diff
pdConv[f].
````````````````````
The output should be mathematical version of "f" instead of text one.