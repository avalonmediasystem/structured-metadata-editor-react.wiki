This section serves as a guide to coding, testing, improving the build process of the Structural Metadata Editor application. 

To get started as a developer, first install the application following the [[Getting Started|Getting-started]] section of this documentation.  

The following the sections are constructed in order to make it easier for a new developer to find his/her way around the application and start contributing. 

## Overview

Each UI component seen in the application is a React component. The application is divided into 3 main sections; 

1. Waveform: Container to accommodate the waveform and button toolbar for interacting with the waveform 
2. Buttons section: Buttons for adding new headings and timespans to the structure 
3. Structure tree: Display the elements of the defined structure in a nested list. Each item in the list can be edited 

All the actions to change/update the structure goes through the Redux store, which manages the consistency of the state throughout the application. 

To view and interact with the waveform, the application uses a 3rd party library, [Peaks.js](https://github.com/bbc/peaks.js). This allows the user to accurately define timespans and give a visual representation of each timespan with respect to time. 