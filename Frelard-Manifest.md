The AddIn manifest (a .tflx file) contains metadata for the add-in and is used for registration. For more details about creating a manifest or its fields, please refer to the documentation on [Create And Use a Tableau Add-In](https://github.com/tableau/ProjectFrelard/wiki/Developer-Docs-:--Create-and-Use-a-Tableau-AddIn-(Project-Frelard)#create-a-manifest-file)

## XSD Validation
The manifest is an XML based file. We have provided an XSD that can be used to validate the user defined XML. The XSD is available [here](https://prerelease.tableau.com/project/version/item.html?cap=52e2710a0793434d82142736c7ab3029&arttypeid={0DD668AE-472C-4E70-B465-35F7AE0DEB6D}&artid={939493D2-8000-4192-857A-67624CBCC35A}). It is highly recommended that the manifest XML is validated before use. 

## Manifest Versioning
The versioning of the manifest is designed to be semantically simple and support compatibility. The version follows the [Major].[Minor] format. Minor upgrades are backwards compatible while major upgrades involve breaking changes. 

## Error Reporting
The error reporting for the invalid XML is still work in progress. For the pre-alpha release, an invalid XML will fail silently and won't be included in the list of available AddIns. This is another important reason to use the XSD for validation before using the AddIn manifest.

