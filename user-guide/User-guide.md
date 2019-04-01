## Usage in Avalon Media System

When creating an item in the Avalon Media System, a user can derive a structure for that item. In the current version, there is an XML editor with a graphical user interface. Structural Metadata Editor will serve the same purpose of this existing editor, with a clearer visual representation of the structure. A major enhancement from the existing editor is that, the user can listen to the audio item and accurately pick the range for a timespan. The 2 figures below show the same structure for an audio file;

|Existing editor| New editor|
|-----------------------------------------------|------------------------------------------|
| [[/user-guide/images/structure-existing.png]] | [[/user-guide/images/structure-new.png]] |

## Initial Structure

When an item is ingested it creates the top element of the structure with the title of the item. Therefore, when you open the editor, the heading element is created for you. The figures below show how it looks initiall;

|Existing editor|New editor|
|-----------------------------------------------|------------------------------------------|
| [[/user-guide/images/root-element-existing.png]] | [[/user-guide/images/root-element-new.png]] |

## Add a New Heading

To add a new heading to the structure; 

1. Click on the ‘Add a Heading’ button, which collapses a form
2. Fill in the ‘Title’ field and select an option from ‘Child Of’ drop-down, which is used to derive the parent element of the new heading within the structure 
3. Click ‘Save’ button to add it to the structure, or ‘Cancel’ button to close the form without saving the new heading 

This is similar to adding a new ‘Div’ element in the existing editor and filling in the label field. The figures below show the 2 editors side-by-side when adding a new heading to the structure. 

|Existing editor| New Editor|
|-----------------------------------------------|------------------------------------------|
| [[/user-guide/images/add-heading-existing.png]] | [[/user-guide/images/add-heading-new.png]] |
|                                               | After saving the new heading,|
|                                               | [[/user-guide/images/new-heading-new.png]]|

## Add a New Timespan

To add a new timespan; 
1. Click on the ‘Add a Timespan’ button, then 
* A new form is collapsed 
* A temporary segment is added to the Waveform in yellow color, with handle on either side of it. The default range for this temporary segment is 60 seconds. The begin and end values of this temporary segment are used as initial values for ‘Begin Time’ and ‘End Time’ fields of the form 
2. Fill in the ‘Title’ field to give a name to the new timespan 
3. To change the time of the new timespan there are 2 options; 
* Using form: type in the desired time value separating hours, minutes, and seconds using “:” 
* Using waveform: drag handles<sup>1</sup> on each side of the temporary segment in waveform, which will update the form to reflect the new values from the temporary segment 
4. Select an option from the ‘Child Of’ drop-down, which determines the parent of the new timespan. 
5. Click ‘Save’ button to add the new timespan to the structure and waveform, or ‘Cancel’ button to close the form without saving 

This is similar to adding a new 'Span’ element in the existing editor and filling in the label, begin, and end fields. The figures below show the 2 editors side-by-side when adding a new timespan to the structure. 

|Existing editor| New editor|
|-----------------------------------------------|------------------------------------------|
| [[/user-guide/images/add-timespan-existing.png]] | [[/user-guide/images/add-timespan-new.png]] |
|                                               | After saving the new timespan,|
|                                               | [[/user-guide/images/new-timespan-new.png]]|

## Editing an Existing Item

To edit existing items, the new editor uses inline edit forms. To open an edit form, click on the pencil icon in the list item in the structure. 

### To edit a heading; 
1. Click on the pencil icon in the heading item, which opens an inline form 
2. Change the ‘Title’ field value 
3. To save the new edits click on the save icon in the inline form, or cancel icon to close the form without saving 

[[ /user-guide/images/edit-heading-new.png ]]

### To edit a timespan;
1. Click on the pencil icon in the time-span item, then 
* An inline form with 3 fields; Title, Begin Time, and End Time is opened 
* The relevant segment is highlighted in the waveform and added handles either side of the segment to make it editable 
2. Change the ‘Title’ field value by typing in, and to change the begin and end times; you can use any of the 2 options used when adding a new time-span 
3. To save the new edits click on the save icon in the inline form, or cancel icon to close the form without saving 

[[ /user-guide/images/edit-timespan-new.png ]]

## Drag and Drop Timespans

To move the existing timespans, to a different zone a ‘Drag-n-Drop' functionality is integrated into each timespan item in the structure. To drag-and-drop a timespan into a different place;

1. Click on the circle icon in the timespan item in the structure
2. The editor shows the possible drop-zones for the selected timespan
[[ /user-guide/images/drag-n-drop-before-new.png ]]
3. Drag the timespan into a preferred zone and release it
[[ /user-guide/images/drag-n-drop-after-new.png ]]
4. Click on the circle icon again

<sup>1</sup>When dragging the handles of the segment in the waveform, the handles will not move over
other timespans. If you want the timespan to go up-to/start from a time that is already occupied
by another timespan, you must edit that timespan first

