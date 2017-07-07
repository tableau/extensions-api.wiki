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
- [tableausoftware.EventListenerManager](#tableausoftwareeventlistenermanager)
- [tableausoftware.TableauEvent](#tableausoftwaretableauevent)
- [tableausoftware.TableauEventName](#tableausoftwaretableaueventname)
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

# tableausoftware.EventListenerManager

Each sheet has its own event listener manager. You add or remove event listeners using the manager object. 

## Methods

- [eventlistenermanager.addEventListener()](#addeventlistener)   
- [eventlistenermanager.removeEventListener()](#removeeventlistener)  

--- 
## addEventListener()  
Adds an event listener to the sheet for the specified event. You chain this method to the `getEventListenerManager` call. 

**Syntax**
```
getEventListenerManager().addEventListener(eventName, handler)  
```

#### Parameters 

 
`eventName` (type **TableauEventName**)  
>Specifies the type of event. See [TableauEventName](#tableausouftwaretableaueventname).  

`handler` (type **function**)  
>Specifies the event listener function to call when the event is triggered.   


#### Returns 
None 

#### Example

```javascript 
   // add a marks selection event listener  
     sheet.getEventListenerManager().addEventListener(tableau.TableauEventName.MARKS_SELECTION, selectionChangedEvent); 

``` 


--- 
## removeEventListener()  
Removes the specified event listener from the worksheet for the specified event. You chain this method to the `getEventListenerManager` call. 


**Syntax**
```
getEventListenerManager().removeEventListener(eventName, handler)  
```

#### Parameters 

 
`eventName` (type **TableauEventName**)  
>Specifies the type of event. See [TableauEventName](#tableausoftwaretableaueventname).  

`handler` (type **function**)  
>Specifies the event listener function to call when the event is triggered.   

#### Returns 
None 


<hr> 

# tableausoftware.MarksEvent


## Methods

- [marksevent.getWorksheet()](#getworksheet)   
- [marksevent.getMarksAsync()](#getmarksaysnc)  


--- 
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

--- 
## getMarksAysnc()  
Returns the selected marks on the worksheet that triggered the event.    

**Syntax**
```
tableausoftware.marksevent.getMarksAsync()  
``` 


#### Parameters   
 
None
 
#### Returns

The selected marks on the worksheet that triggered the event. 


#### Example

```javascript 
   // get the selected marks and pass them to an event handler  
   marksEvent.getMarksAsync().then((selectedMarks) => {
      this.handleSelectedMarks(selectedMarks, sheetName, true);
    }); 

``` 

<hr>  

# tableausoftware.Sheet



## Methods

- [sheet.getEventListenerManager()](#geteventlistnermanager)

`sheet.changeParameterValueAsync(name, value)`    
`sheet.getName()`  
`sheet.getParametersAsync()`  
`sheet.getSheetType()`    
`sheet.getSize()`   

---
## getEventListenerManager()

Each sheet has its own event listener manager, which allows you to create more than one event listener on each sheet. The manager handles adding and removing event listeners. To add an event listener, you first call this method chained with the call to add or remove an event listener. 

*Syntax**
```
tableausoftware.sheet.getEventListenerManager()   
``` 


#### Parameters   
 
None
 
#### Returns

Returns an event manager instance so that you can add or remove an event listener.  


#### Example

```javascript 
   // example calls the manager and adds an event listener for a marks selection event 
      sheet.getEventListenerManager().addEventListener(tableau.TableauEventName.MARKS_SELECTION, this.selectionChangedEvent);

``` 


<hr>

# tableausoftware.TableauEvent

## Methods

- [tableauevent.getSheet()](#getsheet)
- [tableauevent.getEventName()](#geteventname) 


## tableauevent.getSheet()
Gets the sheet object associated with the event. 


## tableauevent.getEventName()  
Gets the name of the event (a string value). The names of the events are enumerated in [TableauEventName](#tableausouftwaretableaueventname).


<hr> 

# tableausoftware.TableauEventName  
Defines strings passed to the `worksheet.addEventListener` and `worksheet.removeEventListener` methods. The values of the enums are all lowercase strings with no underscores. For example, MARKS_SELECTION is `marksselection`. Either the fully-qualified enum (tableau.TableauEventName.FILTER_CHANGE) or the raw string (filterchange) is acceptable.

 Name | Event Class Passed in the Callback |Description
 | :---  | :--- | :----
CUSTOM_VIEW_LOAD | CustomViewEvent  | Raised when a custom view has finished loading. 
CUSTOM_VIEW_REMOVE  | CustomViewEvent | Raised when the user removes a custom view. 
CUSTOM_VIEW_SAVE  | CustomViewEvent |  Raised when the user saves a new or existing custom view. 
CUSTOM_VIEW_SET_DEFAULT  | CustomViewEvent | Raised when a custom view has been made the default view for this  visualization. 
FILTER_CHANGE | FilterEvent | Raised when any filter has changed state. The worksheet object may not be interactive yet. 
FIRST_INTERACTIVE | FirstInterActive | This event is raised after the callback function (if any) has been called during initialization.   
FIRST_VIZ_SIZE_KNOWN | FirstVizSizeKnown |  Raised when the size of the viz (dashboard) is first established.  
MARKS_SELECTION | MarksEvent | Raised when marks are selected or deselected. 
MARKS_HIGHLIGHT | MarksHighlight | Raised when marks are highlighted. 
PARAMETER_VALUE_CHANGE | ParameterEvent | Raised when any parameter has changed state. 
STORY_POINT_SWITCH | StoryPointSwitchEvent |Raised after a story point becomes active. 
TAB_SWITCH |  TabSwitchEvent | Raised after the tab switched, but the Viz object may not yet be interactive. 
TOOLBAR_STATE_CHANGE | ToolBarStateChange | Raised when the state of the specified toolbar button changes. 
VIZ_RESIZE | VizResizeEvent | Raised every time the frame size is calculated from the available size and the Viz object's published size.  
<hr>  

# tableausoftware.Worksheet 

Represents a workbook sheet in a workbook or a workbook sheet in the dashboard object. You can get instances of a worksheet object from dashboard objects with the `getWorksheets()` method. 

#### Constructor 
There is no public constructor. You can get instances of a worksheet object from dashboard objects with the `getWorksheets()` method. 
 
## Methods

- [worksheet.getParentDashboard()](#getparentdashboard)   
- [worksheet.getSelectedMarksAsync()](#getselectedmarksasync) 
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
## getSelectedMarksAsync()   
Gets the collection of marks that are currently selected.


**Syntax**
```
worksheet.getSelectedMarksAsync()
```

#### Parameters 
None

#### Returns
If the promise succeeds, the method returns the collection of marks currently selected. 

#### Example

```JavaScript
sheet.getSelectedMarksAsync().then((selectedMarks) => {
        this.handleSelectedMarks(selectedMarks, sheetName, false);
      });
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
