# Editor documentation
This is page breaks down the file editor function and how to use all its functions

## editFile parameters
* `path` - A string to show the location of the file
* `options` - A object of custom options for the editor

## editFile options
* `stringify_width` (Number): The JSON stringify indent width (default: `2`)
* `stringify_fn` (Function): A function used by `JSON.stringify`
* `stringify_eol` (Boolean): Whether to add the new line at the end of the file or not (default: `false`)
* `ignore_dots` (Boolean): Whether to use the path including dots or have an object structure (default: `false`)
* `autosave` (Boolean): Save the file when setting some data in it

## Example
```js
// Starting editor instance
const file = json.editFile("example.json", {autosave: true});
```
> 
### Getting started
```js
// Reference package
const json = require("@acegoal07/json-editor");

// Starting editor instance
const file = json.editFile("example.json");
```
