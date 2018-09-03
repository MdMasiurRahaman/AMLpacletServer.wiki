A package can be installed using the command **PacletInstall** in Mathematica in the following ways:

1) Download the desired package from the GitHub repository https://github.com/MdMasiurRahaman/AML_PacletServer/tree/master/AML_paclets and install that using the full path to the downloaded **.paclet** file.

For example, if **_HaneeshPackages-1.0.0.paclet_** was downloaded into the ~/Downloads directory, then evaluate

````````````````````diff
PacletInstall["~/Downloads/HaneeshPackages-1.0.0.paclet"]
````````````````````

2) Use the URL address and install it.

For example to install the **"HaneeshPackages"** use the following command in Mathematica
````````````````````diff
PacletInstall["HaneeshPackages", 
 "Site" -> "http://github.com/MdMasiurRahaman/AML_PacletServer"]
````````````````````

However, if it shows error as 
````````````````````diff
**PacletSiteUpdate**::err: An error occurred attempting to update paclet information from site http://github.com/MdMasiurRahaman/AML_PacletServer. Does not appear to be a valid paclet site

**PacletInstall**::notavail: No paclet named HaneeshPackages is available for download from any currently enabled paclet sites.
````````````````````
It might be due to not having accessibility to the private GitHub repository. In those cases downloading the .paclet file is recommended.