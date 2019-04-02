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

## Interacting with Waveform

The waveform visualizes the timespans in the structure against the time of the audio file. To change segments in the waveform, the timespans in the structure needs to be edited.

### Validation Rules

1. Segments do not overlap, this applies to timespans in the structure

2. When editing a timespan, the editable segment appearing in the waveform in yellow color has drag-able handles on either side. These handles cannot be dragged over another segment

[[ /user-guide/images/editing-timespan-new.png ]]

3. When adding a new timespan, if the time ahead of the current time of the play-head in the waveform is already filled with segments, the editor emits an alert

[[ /user-guide/images/add-timespan-alert-no-space.png ]]

Details on adding/editing the structure with the Structural Metadata Editor is in the [[Editing Structure | Editing-structure ]] of this documentation.