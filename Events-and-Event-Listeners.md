In Frelard, event handling operates at the sheet level. You can add event listeners on individual sheets in a dashboard, or on the entire dashboard itself. When the specified event is raised, the callback method you provide is called. 

Frelard supports a range of events and provides methods for adding and removing event listeners. To manage the event listener, each sheet has something called an *event listener manager*. The manager provides a way to add or remove multiple events on different sheets. 

For example, a marks selection event can be raised for a particular sheet in a dashboard. Because a dashboard is also a sheet, a marks selection event could be raised on  any marks selection in the entire dashboard. Each event contains an anonymous object with information pertaining to that event, such as the type or name of event and sheet the event occurred on.
Listening to an event is done by calling the `addEventListener(type, callback)` method and passing in a callback function to handle the event. 

## Add an event listener  

1. Get the sheet object that you want to observe (this could be an individual sheet, or it could be the whole dashboard). 
2. Get the event listener manager for the sheet object, by calling `getEventListenerManager()`. 
3. Add the event listener by calling `addEventListener` and specifying the name of the event callback method to call. The event must be one of the supported types defined in the `TableauEventName` enumeration.  See the [API Reference](https://github.com/tableau/ProjectFrelard/wiki/Tableau-AddIn-JavaScript-API-Reference)

### Example 

In most cases, you would create an event listener by chaining the methods.

```javascript   
sheet.getEventListenerManager().addEventListener(tableau.TableauEventName.MARKS_SELECTION, selectionChangedEvent);
```  

For more information, check out the SelectedMarksDemo.