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
In order to verify the installation is done with correct "Context", check the paclet information using the command "PacletInformation". For example, to check the installation of "HaneeshPackages" use
 
````````````````````diff
PacletInformation["HaneeshPackages"],
````````````````````
and the output should be

````````````````````diff
{Name->HaneeshPackages,Version->1.0.0,BuildNumber->,Qualifier->,WolframVersion->10.0+,
SystemID->All,Description->Create partial differential operator symbols.,Category->,
Creator->Haneesh Kesari,Publisher->,Support->,Internal->False,Location->
C:\Users\masiu\AppData\Roaming\Mathematica\Paclets\Repository\HaneeshPackages-1.0.0,
Context->{HaneeshPackages`},Enabled->True,Loading->Manual}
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