> <div class="alert alert-info">
>     <b>Important:</b> More coming soon! This section is under construction and might not reflect all the available functionality of the ProjectFrelard library. See the most recent version of the library for more information: <code>tableau-addin-0.0.1.js</code>
>     
> </div> 

<hr>  

#  tableau.addIn 
This is the base class and namespace for a Tableau add-in. You declare the type of add in the manifest file (.tflx). A `tableu.addIn` object has only one method, which is used to initialize the add-in. 
 
### Methods


initializeAsync()  
>Calls the bootstrapping code to set up communications with Tableau and initializes the add-in.   

 
#### Parameters   
 
None
 
#### Returns

None

#### Example

```javascript
    tableau.addIn.initializeAsync().then(function() {

      // Initialization succeeded! Do something!
     
    }, function(err) {

      // Something went wrong in initialization. Report the error!
      //  console.log("Error while Initializing: ", err.toString()); 
      
    });
```


<hr>  

# tableau.addIn.dashboardContent  

The DashboardContent namespace is the parent space for everything related to embedding the add-in into a dashboard. This namespace gives the add-in access to the dashboard it is contained in and access to all the sheets in the dashboard. 

### Methods


getDashboard()  
>Calls the bootstrapping code to set up communications with Tableau and initializes the add-in.   

 
#### Parameters   
 
None
 
#### Returns

None

#### Example

```javascript 
   // get the dashboard object 
   var dashboard = tableau.addIn.dashboardContent.getDashboard(); 

``` 


<hr>  

## tableau.addIn.Settings  

`tableau.addIn.settings.erase(key)`  
`tableau.addIn.settings.get(key)`  
`tableau.addIn.settings.getAll()`  
`tableau.addIn.settings.isModified()`  
`tableau.addIn.settings.saveAsync()`   
`tableau.addIn.settings.set(key, value)`  

<hr>  

### tableau.addIn.Environment  

`tableau.addIn.environment.getApiVersion()`  
`tableau.addIn.environment.getContext()`  
`tableau.addIn.environment.getLanguage()`  
`tableau.addIn.environment.getLocale()`  
`tableau.addIn.environment.getMode()`  
`tableau.addIn.environment.getOperatingSystem()`  
`tableau.addIn.environment.getTableauVersion()`  


<hr>  

### tableausoftware.Dashboard


`dashboard.getObjects()`  
`dashboard.getWorksheets()`



<hr>  

### tableausoftware.Sheet


`sheet.changeParameterValueAsync(name, value)`  
`sheet.getEventListenerManager()`  
`sheet.getName()`  
`sheet.getParametersAsync()`  
`sheet.getSheetType()`    
`sheet.getSize()`   



<hr>  

### tableausoftware.Worksheet 

 
|     | 
|:--- |  
**worksheet.getParentDashboard()**  

Returns the Dashboard object to which this Worksheet belongs (if it’s on a dashboard). Otherwise, it returns null.


|     | 
|:--- |  
**worksheet.getSummaryDataAsync(options)** 

Gets aggregated data for the fields used in the currently active sheet and returns it as a `DataTable` object. 
The method takes an optional parameter object that sets properties for the returned data.  

**Options**  
`ignoreAliases` (`bool`)  
>Do not use aliases specified in the data source in Tableau. Default is false.  

`ignoreSelection` (`bool`)  
>Only return data for the currently selected marks. Default is false.  

`maxRows` (`int`)  
>The number of rows of data that you want to return. Enter 0 to return all rows.



|     | 
|:--- | 
**worksheet.getUnderlyingDataAsync(options)**  

**Options**   
`ignoreAliases` (`bool`)  
>Do not use aliases specified in the data source in Tableau. Default is false.  

`ignoreSelection` (`bool`)  
>Only return data for the currently selected marks. Default is false.  

`includeAllColumns` (`bool`) 
>Return all the columns for the data source. Default is false. 

`maxRows` (`int`)  
>The number of rows of data that you want to return. Enter 0 to return all rows.


