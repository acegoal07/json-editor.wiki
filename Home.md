# json-editor Documentation 
This is wiki contains a breakdown of the package and how to use each function

## Installation
```sh
npm i @acegoal07@json-editor
```

## Available tools
* `editFile` - Creates an editor instance for the specified file
* `createFile` - Creates a json file
* `createFileEditor` - Creates a new file and passes it with the editor attached already
* `deleteFile` - Deletes the specified json file
* `copyFile` - Duplicates the file you specify
* `moveFile` - Moves the file from the old location to the new location
* `renameFile` - Renames the specified file to the new provided name
* `readFile` - Returns the data from the specified file
* `readAllFiles` - Retunes a map filed with all the data from the files

## Creating editor
```js
// Reference package
const json = require("@acegoal07/json-editor");

// Starting editor instance
const file = json.editFile("example.json");
```