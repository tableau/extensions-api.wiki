> <div class="alert alert-info">
>     <b>Important:</b> More coming soon! This section is under construction and might not reflect all the available objects and methods of the ProjectFrelard library. See the most recent version of the library for more information: <code>tableau-addin-0.0.1.js</code>
>     
> </div> 
  
#### Frelard Add-in JavaScript Objects

- [tableau.addIn](#tableauaddin)
- [tableau.addIn.DashboardContent](#tableauaddindashboardcontent)
- [tableau.addIn.Settings](#tableauaddinsettings)  
- [tableau.addIn.Environment](#tableauaddinenvironment)  
- [tableausoftware.Dashboard](#tableausoftwaredashboard)  
- [tableausoftware.MarksEvent](#tableausoftwaremarksevent)  
- [tableausoftware.Sheet](#tableausoftwaresheet) 
- [tableausoftware.Worksheet](#tableausoftwareworksheet)   





<hr>  

#  tableau.addIn 
This is the base class and namespace for a Tableau add-in. You declare the type of add in the manifest file (.tflx). A `tableu.addIn` object has only one method, which is used to initialize the add-in. 
 
## Methods
[tableau.addIn.initializeAsync()](#initializeasync)   

---
## initializeAsync()  
Calls the bootstrapping code to set up communications with Tableau and initializes the add-in.   

**Syntax**  
```
tableau.addIn.initializeAsync()
``` 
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

# tableau.addIn.DashboardContent  

The DashboardContent namespace is the parent space for everything related to embedding the add-in into a dashboard. This namespace gives the add-in access to the dashboard it is contained in and access to all the sheets in the dashboard. 
You can use anything in this namespace if your add-in is registered as a dashboard add-in.

## Methods

[tableau.addIn.dashboardContent.getDashboard()](#getdashboard)  

--- 
## getDashboard()  
Returns the dashboard object that contains the add-in.   

**Syntax**
```
tableau.addIn.dashboardContent.getDashboard()  
``` 
 
#### Parameters   
 
None
 
#### Returns

The dashboard object that contains the add-in. 

#### Example

```javascript 
   // get the dashboard object 
   var dashboard = tableau.addIn.dashboardContent.getDashboard(); 

``` 


<hr>  

# tableau.addIn.Settings  

`tableau.addIn.settings.erase(key)`  
`tableau.addIn.settings.get(key)`  
`tableau.addIn.settings.getAll()`  
`tableau.addIn.settings.isModified()`  
`tableau.addIn.settings.saveAsync()`   
`tableau.addIn.settings.set(key, value)`  

<hr>  

# tableau.addIn.Environment  

`tableau.addIn.environment.getApiVersion()`  
`tableau.addIn.environment.getContext()`  
`tableau.addIn.environment.getLanguage()`  
`tableau.addIn.environment.getLocale()`  
`tableau.addIn.environment.getMode()`  
`tableau.addIn.environment.getOperatingSystem()`  
`tableau.addIn.environment.getTableauVersion()`  


<hr>  

# tableausoftware.Dashboard


`dashboard.getObjects()`  
`dashboard.getWorksheets()`

<hr>

# tableausoftware.MarksEvent

## Methods

- [marksevent.getWorksheet()](#getWorksheet)   
- [marksevent.getMarksAsync()](#getmarksaysnc)  



## getWorksheet()  
Returns the worksheet object that is associated with the event.   

**Syntax**
``` 
tableausoftware.marksevent.getWorksheet()
``` 

#### Parameters   
 
None
 
#### Returns

Returns the worksheet object that is associated with the event.


#### Example

```javascript 
   // get the name of the worksheet  
   const sheetName = marksEvent.getWorksheet().getName(); 

``` 


## getMarksAysnc()  
Returns the selected marks on the worksheet that triggered the event.    

**Syntax**
```
tableausoftware.marksevent.getMarksAsync()  
``` 


#### Parameters   
 
None
 
#### Returns

Returns the selected marks on the worksheet that triggered the event. 


#### Example

```javascript 
   // get the selected marks and pass them to an event handler  
   marksEvent.getMarksAsync().then((selectedMarks) => {
      this.handleSelectedMarks(selectedMarks, sheetName, true);
    }); 

``` 

<hr>  

# tableausoftware.Sheet


`sheet.changeParameterValueAsync(name, value)`  
`sheet.getEventListenerManager()`  
`sheet.getName()`  
`sheet.getParametersAsync()`  
`sheet.getSheetType()`    
`sheet.getSize()`   



<hr>  

# tableausoftware.Worksheet 

Represents a workbook sheet in a workbook or a workbook sheet in the dashboard object. You can get instances of a worksheet object from dashboard objects with the `getWorksheets()` method. 

#### Constructor 
There is no public constructor. You can get instances of a worksheet object from dashboard objects with the `getWorksheets()` method. 
 
## Methods

- [worksheet.getParentDashboard()](#getparentdashboard)   
- [worksheet.getSummaryDataAsync()](#getsummarydataasync)  
- [worksheet.getUnderlyingDataAsync()](#getunderlyingdataasync)  



---
## getParentDashboard() 
Returns the dashboard object to which this worksheet belongs.

**Syntax**  
```
worksheet.getParentDashboard()
``` 

#### Parameters   
>None
 
#### Returns
>Returns the dashboard object.

#### Example

```javascript 
   // get the dashboard object 
   var dashboard = worksheet.getParentDashboard() ; 

``` 

---
## getSummaryDataAsync()   
Gets aggregated data for the fields used in the currently active sheet and returns it as a `DataTable` object. 
The method takes an optional parameter, a `GetSummaryDataOptions` object, which is a key/value collection that sets properties for the returned data.  

**Syntax**
```
worksheet.getSummaryDataAsync(GetSummaryDataOptions options)
```

Gets aggregated data for the fields used in the currently active sheet and returns it as a `DataTable` object. 
The method takes an optional parameter, a `GetSummaryDataOptions` object, which is a key/value collection that sets properties for the returned data.  

#### Parameters 
The `GetSummaryDataOptions` object is a key/value collection or dictionary. 
 
`ignoreAliases` (`bool`)  
>Do not use aliases specified in the data source in Tableau. Default is false.  

`ignoreSelection` (`bool`)  
>Only return data for the currently selected marks. Default is false.  

`maxRows` (`int`)  
>The number of rows of data that you want to return. Enter 0 to return all rows.


#### Returns
Returns a `DataTable` for the selected sheet with the aggregated data.

#### Example

Create the `GetSummaryDataOptions` for the returned data. 

```javascript
                options = {
                    maxRows: 10, // Max rows to return. Use 0 to return all rows
                    ignoreAliases: false,
                    ignoreSelection: true,
                };
```
Call the method with the options. 

```javascript

 var dataTable = sheet.getSummaryDataAsync(options) ;

```


---
## getUnderlyingDataAsync()   

Gets data for all fields used in the currently active sheet and returns it as a `DataTable` object. 
The method takes an optional parameter, a `GetUnderlyingDataOptions` object, which is a key/value collection that sets properties for the returned data.  

**Syntax**
```
worksheet.getUnderlyingDataAsync(GetUnderlyingDataOptions options)  
```

#### Parameters 
The `GetUnderlyingDataOptions` object is a key/value collection or dictionary. 
 
`ignoreAliases` (`bool`)  
>Do not use aliases specified in the data source in Tableau. Default is false.  

`ignoreSelection` (`bool`)  
>Only return data for the currently selected marks. Default is false.  

`includeAllColumns` (`bool`) 
>Return all the columns for the data source. Default is false. 

`maxRows` (`int`)  
>The number of rows of data that you want to return. Enter 0 to return all rows.

#### Returns
Returns a `DataTable` for all fields in the selected sheet.


#### Example

Create the `GetUnderlyingDataOptions` for the returned data. 

```javascript
                options = {
                    maxRows: 10, // Max rows to return. Use 0 to return all rows
                    ignoreAliases: false,
                    ignoreSelection: true,
                    includeAllColumns: false
                };
```
Call the method with the options. 

```javascript

 var dataTable = worksheet.getUnderlyingDataAsync(options) ;

```
