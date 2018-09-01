## Via PacletInfo.m

Customization is recommended through modification of **"PacletInfo.m"** file of the package. A good example of a customized file can be considered [this](https://github.com/b3m2a1/mathematica-BTools/blob/master/PacletInfo.m).

More information can be added via the custom **"PacletServer"** extension. Here's an example of the things that can be added to this extension:
````````````````diff
{
    "PacletServer",
    "Tags" -> { "tag1", "tag2", ...},
    "Categories" -> {"Category1", "Category2", ...},
    "Description" -> "Long-form description for the page",
    "License" -> "YourLicense"
  }
````````````````
The **"Tags"** and **"Categories"** will go into the search functionality and the **"License"** will display on the page. Providing **"Description"** of the package is encouraged instead of the default when building the page.