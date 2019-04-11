The process for packaging the Structural Metadata Editor for consumption into Avalon 6/7 goes as follows...

When you're ready to create a new package to import into Avalon 6/7, first we need to isolate only the necessary files from this application:

`yarn package` will place all necessary files into the `/package-files` folder.

Next, we need to copy the files in `/package-files` into the `/src' directory in this repository: https://github.com/avalonmediasystem/react-structural-metadata-editor 

...instructions continued in `react-structural-metadata-editor` Github pages.