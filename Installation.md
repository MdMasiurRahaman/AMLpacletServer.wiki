A package can be installed using the command **PacletInstall** in Mathematica in the following ways:


1) Use the **URL address** and install it. On GitHub, the shareable download link, or raw file download URL is in the format:

````````````````````diff
http://raw.githubusercontent.com/user/repository/branch/filename
````````````````````
For example to install the **"HaneeshPackages"** use the following command in Mathematica
````````````````````diff
PacletInstall["HaneeshPackages", 
 "Site" -> 
  "http://raw.githubusercontent.com/MdMasiurRahaman/AMLpacletServer/master/AMLpaclets"]
````````````````````

2) Download the desired package from the GitHub repository https://github.com/MdMasiurRahaman/AMLpacletServer/tree/master/AMLpaclets and install that using the full path to the downloaded **.paclet** file.

For example, if **_HaneeshPackages-1.0.0.paclet_** was downloaded into the ~/Downloads directory, then evaluate

````````````````````diff
PacletInstall["~/Downloads/HaneeshPackages-1.0.0.paclet"]
````````````````````