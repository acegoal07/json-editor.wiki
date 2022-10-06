This page contains a breakdown of the file manipulation tools and how to use them

# I have started work on a new package which will contain all these features and more when this package is released all these tools will be deprecated within the the jsonEditor package

# Tools
* `createFile` - Creates a json file
* `deleteFile` - Deletes the specified json file
* `copyFile` - Duplicates the file you specify
* `moveFile` - Moves the file from the old location to the new location
* `renameFile` - Renames the specified file to the new provided name
* `readFile` - Returns the data from the specified file
* `readAllFiles` - Returnes the data from all the json files in a folder either as a map or array
* `fileExist` - Returns a boolean whether or not the file exits
* `folderExist` - Returns a boolean whether or not the folder exits

# Important info
The documentation for the none sync version of functions covers the sync verions as well as they fuction the same

# Breakdown
This is a breakdown of the functions

***
## `createFile(path, data)`
**Parameters**
* `path` - The path to the file location
* `data` - The data you would like to populate the file with

**Example**
```js
json.createFile("file.json", 
   `{
      "Hello": "World!"
    }`
);
```

***
## `deleteFile(path)`
**Parameters**
* `path` - The path to the file location

**Example**
```js
json.deleteFile("file.json");
```

***
## `copyFile(path, copyPath)`
**Parameters**
* `path` - The path to the file location
* `copyPath` - The path to the location you want the new file saved

**Example**
```js
json.copyFile("file.json", "archive/copy-file.json");
```

***
## `moveFile(oldPath, newPath)`
**Parameters**
* `oldPath` - The path to the JSON file
* `newPath` - The path to the location you want to move the file

**Example**
```js
json.moveFile("file.json", "archive/file.json");
```

***
## `renameFile(path, newName)`
**Parameters**
* `path` - The path to the JSON file
* `newName` - The new name that will be set for the file

**Example**
```js
json.renameFile("file.json", "old-file.json");
```

***
## `readFile(path)`
**Parameters**
* `path` - The path to the JSON file

**Returns**
* Returns the data from the specified file

**Example**
```js
json.readFile("file.json");
```

***
## `readAllFile(path, format)`
**Parameters**
* `path` - The path to the folder containing the files
* `format` - Allows you to switch how the data is returned (default: `Map`) 

**Returns**
* Returnes the data from all the json files in a folder either as a map or array

**Example**
```js
// Map return example
json.readAllFiles("files");

// Array return example
json.readAllFiles("files", "Array")
```

***
## `fileExist(path)`
**Parameters**
* `path` - The path to the file

**Returns**
* Returns a boolean whether or not the file exits

**Example**
```js
json.fileExist("file.json");
```

***
## `folderExist(path)`
**Parameters**
* `path` - The path to the folder

**Returns**
* Returns a boolean whether or not the folder exits

**Example**
```js
json.folderExist("Archive");
```