This page contains a breakdown of the file manipulation tools and how to use them

# Tools
* `createFile` - Creates a json file
* `createFileEditor` - Creates a new file and passes it with the editor attached already
* `deleteFile` - Deletes the specified json file
* `copyFile` - Duplicates the file you specify
* `moveFile` - Moves the file from the old location to the new location
* `renameFile` - Renames the specified file to the new provided name
* `readFile` - Returns the data from the specified file
* `readAllFiles` - Retunes a map filed with all the data from the files

# Breakdown
This is a breakdown of the functions

***
## `createFile(path, data)`
**Parameters**
* `path` - The path to the file location
* `data` - The data you would like to populate the file with

***
## `createFileEditor(path, {data, editorOptions})`
**Parameters**
* `path` - The path to the file location
* `data` - The data you would like to populate the file with
* `editorOptions` - An object of the settings used by the editor

**Returns**
* Returns an instance of the `JsonEditor`

***
## `deleteFile(path)`
**Parameters**
* `path` - The path to the file location

***
## `copyFile(path, copyPath)`
**Parameters**
* `path` - The path to the file location
* `copyPath` - The path to the location you want the new file saved

***
## `moveFile(oldPath, newPath)`
**Parameters**
* `oldPath` - The path to the JSON file
* `newPath` - The path to the location you want to move the file


***
## `renameFile(path, newName)`
**Parameters**
* `path` - The path to the JSON file
* `newName` - The new name that will be set for the file

***
## `readFile(path)`
**Parameters**
* `path` - The path to the JSON file

**Returns**
* Returns the data from the specified file

***
## `readAllFile(path)`
**Parameters**
* `path` - The path to the folder containing the files

**Returns**
* Retunes a map filed with all the data from the files in the folder