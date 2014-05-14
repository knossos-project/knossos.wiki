This is a short explanation of how to update the documentation, so that it is displayed in KNOSSOS. (Since KNOSSOS 4)

## Prerequisite
you must have Qt Creator installed.
## Step by step
  * update the documentation html files 
  * in doc.qhp adjust the sections, keywords and files
  * in the cmd prompt navigate to the doc folder and run
    
    `qhelpgenerator doc.qhp -o doc.qch`
    
    `qcollectiongenerator collection.qhcp -o collection.qhc`