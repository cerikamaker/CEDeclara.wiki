# Data Source

CE-Declare is a file based PWA that is prepared to work later also with a database.
CE-Declare needs to kinds of files.
- The declaration
- base data

## Base Data

The base data contains all information about persons and products, that are relevant for the declaration.
To make it easier for the PWA, it should be only one file in Json-format.
To avoid, that the user needs to load the file every time by hand, the filehandler must be saved in the browser.
Also the data inside the file is saved in the browser so that it can be used independent.
The browser data can be synchronized by pushing a button.

> This means, CE-Declara is using the base-data inside the browser.
>
> Only if necessary, the user can synchronize the file.

### Versions

To handle this behavior the json file and all the data entities must have a version.
So the PWA can compare the stored data with the actual base file.
