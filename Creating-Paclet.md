# Creating paclet

First ensure that the matheamatica package is written following the [standard structure](https://reference.wolfram.com/workbench/index.jsp?topic=/com.wolfram.eclipse.help/html/tasks/applications/packages.html).
In order to crate paclet, one need to generate PacletInfo.m file. On may use the following code: 

````````````````````diff
Pacletinfo = Paclet[Name -> "HaneeshPackages",
    Version -> "1.0.0",
    MathematicaVersion -> "10.0+",
    Description -> "Create partial differential operator symbols.",
    Creator -> "Haneesh Kesari"];

Export["PacletInfo.m", Pacletinfo];.
````````````````````
The above code is although sufficient to make it possible to pack and install a paclet, but not for making it loadable with Needs. To load the package with Needs command in mathematica, we need to add the "Kernel" extension:

````````````````````diff
Pacletinfo = Paclet[Name -> "HaneeshPackages",
   Version -> "1.0.0",
   MathematicaVersion -> "10.0+", 
   Description -> "Create partial differential operator symbols.", 
   Creator -> "Haneesh Kesari",
   Extension ->
    {
     {"Kernel", Root -> ".", Context -> "HaneeshPackages`"}
     }
   ];

Export["PacletInfo.m", Pacletinfo];.
````````````````````

