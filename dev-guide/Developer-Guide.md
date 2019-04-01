This section serves as a guide to coding, testing, improving the build process of the Structural Metadata Editor application. 

To get started as a developer, first install the application following the [[Getting Started|Getting-started]] section of this documentation.  

The following the sections are constructed in order to make it easier for a new developer to find his/her way around the application and start contributing. 

## Overview

Each UI component seen in the application is a React component. The application is divided into 3 main sections; 

1. Waveform: Container to accommodate the waveform and button toolbar for interacting with the waveform 
2. Buttons section: Buttons for adding new headings and timespans to the structure 
3. Structure tree: Display the elements of the defined structure in a nested list. Each item in the list can be edited 

All the actions to change/update the structure goes through the Redux store, which manages the consistency of the state throughout the application. 

To view and interact with the waveform, the application uses a 3<sup>rd</sup> party library, [Peaks.js](https://github.com/bbc/peaks.js). This allows the user to accurately define timespans and give a visual representation of each timespan with respect to time. 

<kbd>[[ /dev-guide/images/sme-overview.png|alt=Overview of the main components interacting with each other within application and external components]]</kbd>


## Peaks.js - 3<sup>rd</sup> party library

This is a modular JavaScript component developed by [BBC R&D](https://www.bbc.co.uk/rd) to display and interact with audio waveforms in a browser. This helps users to clip audio segments accurately with back-end API serving waveform data in either `.dat` or `. json` formats. In this application we are using a JSON file to serve the audio waveform data, which is constructed in accordance with a format Peaks.js supports. 

When initializing the Peaks for this application we are providing a basic set of options to configure the Peaks instance. A comprehensive list of configurations can be found in their [GitHub repository](https://github.com/bbc/peaks.js#configuration).
Most of these have default values and set to default when you initialize Peaks, except for `container`, `mediaElement`, and either of `dataUri` or `audioContext` Know more about using `dataUri` or `audioContext` [here](https://github.com/bbc/peaks.js#web-audio-based-waveforms).
The specific options for the Peaks instance in this application are in [`/src/containers/WaveformContainer.js/`](https://github.com/avalonmediasystem/structured-metadata-editor-react/blob/master/src/containers/WaveformContainer.js#L13-L23);
```
// Peaks options
const peaksOptions = {
  container: null,
  mediaElement: null,
  dataUri: null,
  dataUriDefaultFormat: 'json',
  keyboard: true,
  pointMarkerColor: '#006eb0',
  showPlayheadTime: true,
  zoomWaveformColor: 'rgba(217, 217, 217, 1)'
};
```

And the alternating colors for segment display and segments in edit mode in the application are derived in the [`/src/services/WaveformDataUtils.js`](https://github.com/avalonmediasystem/structured-metadata-editor-react/blob/master/src/services/WaveformDataUtils.js#L1-L2);

```
// Colors for segments from Avalon branding pallette
const COLOR_PALETTE = ['#80A590', '#2A5459', '#FBB040'];
```

## Use of Data

There are 2 data sources used to populate the UI components of the application.  
1. _Structure.json_ 
This is the data source required to populate the tree-like nested structure in the application. This data structure contains 2 types of elements; `div` and `span`, which helps the application to derive whether an element is a heading or a timespan. An example of a heading element is, 
```
{ “type”: “div”, “label”: “sample-heading”, “items”: [ ] } 
```
The ‘items’ array in the heading element can contain any combination of heading and timespan elements. An example of a timespan element is, 
```
{ “type”: “span”, “label”: “sample-span”, “begin”:”00:00:00.00”, “end”:”00:34:00.00” } 
```
Timespans in this data structure are used to populate the segments within the Peaks instance. 

2. _Waveform.json_
This is the data source for the Peaks instance within the application. The URL of this JSON file is provided for `dataUri` option for initializing the Peaks instance. Peaks.js library uses this to populate the Waveform in the application. The Peaks instance initialized at the start of the application is bound to a state variable in the Redux store. 

## Using Your Own Data
The application uses a sample master file hosted in a server at Indiana University (www.spruce.dlib.indiana.edu) by default. 

There are 2 ways you can change this in [`/src/api/Utils.js`](https://github.com/avalonmediasystem/structured-metadata-editor-react/blob/master/src/api/Utils.js#L6-L8) file; 

1. Use a different back-end server: change the value of the `BASE_URL` to as follows; 
```
const BASE_URL = useLocalData ? 
'http://localhost:3123/data/mock-response-' 
: ‘<URL_of_your_back-end_server>’; 
```
2. Use local data: change the `useLocalData` flag’s value to true as follows; 
```
const useLocalData = true; 
```
This will look for the master files in your [`/public/data/`](https://github.com/avalonmediasystem/structured-metadata-editor-react/tree/master/public/data) directory instead of requesting it from a back-end server. Now, edit/replace the [`/public/data/mock-response-structure.json`](https://github.com/avalonmediasystem/structured-metadata-editor-react/blob/master/public/data/mock-response-structure.json)<sup>1</sup> and [`/public/data/mock-response-waveform.json`](https://github.com/avalonmediasystem/structured-metadata-editor-react/blob/master/public/data/mock-response-waveform.json)<sup>2</sup> with your data. 

## State Management
The application uses Redux for state management throughout the whole application. Redux is a predictable state container used in JavaScript application, and React-Redux is the official React binding for Redux.  

There are sets of action creators and reducers for each state variable in the Redux store. These action creators and reducers are in [`/src/actions`](https://github.com/avalonmediasystem/structured-metadata-editor-react/tree/master/src/actions) and [`/src/reducers`](https://github.com/avalonmediasystem/structured-metadata-editor-react/tree/master/src/reducers) directories respectively.  

There are 3 state variables in the Redux store; 
1. _smData_: an array of elements from the structure.json. Every time a user performs an action to change the structure, an action is dispatched to the store to change this state variable 

2. _peaksInstance_:  an object containing two properties; 
* peaks: Peaks instance derived for the entire application, using Peaks.js `init()` function. Every time an action is performed to change the structure, which has an impact on the Peaks instance, an action is dispatched to Redux store to update this state variable. For an example: editing an existing timespan -> this will change the respective segment in the Peaks instance
* events: Subscription to the ‘segments.dragged’ event using `rxjs` Observables. This event subscription is used to get the values from the Peaks library when a user is editing segments by dragging handles in the waveform

3. _forms_: an object containing couple of Boolean values (all set to `false` at initialization) to maintain application-wide status for showing and hiding different UI components;
* editingDisabled: this allows the application to maintain its data integrity by permitting only one action to be performed at a given time. For an example: when editing an item this Boolean values is used to disable all the other buttons and forms, which can be used to mutate data

<kbd>[[ /dev-guide/images/editing-disabled.png| alt=All the other editing and updating action buttons disabled when editing a timespan ]]</kbd>

* structureRetrieved: this Boolean flag is used to conditionally suppress UI components that gets updated when the API call to fetch structure.json fails. In place of the relevant UI components, an alert for the error message is shown

<kbd>[[ /dev-guide/images/structure-error.png| alt=Error alert when API call to fetch structure.json fails ]]</kbd>

* waveformRetrieved: this functions similar to the `structureRetrieved` flag, instead of Structure.json this is set to `true` when Waveform.json is successfully retrieved

<kbd>[[ /dev-guide/images/waveform-error.png| alt=Error alert when API call to fetch waveform.json fails ]]</kbd>

<sup>1</sup>The root element/outer-most element in the structure must be present. The notion of an
empty structure is a JSON with just one element with the type of ‘div’

<sup>2</sup>Since we are using a third-party library Peaks.js to render the waveform in the application, the format of the JSON must be in accordance with the format specified in the Peaks.js
library