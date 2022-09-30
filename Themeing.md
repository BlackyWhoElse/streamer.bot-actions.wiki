> ⚠ This is work in progress and is not implemented in any release yet ⚠

## Settings inside a widget
In every widget you will find a theme folder with a default theme.
Duplicate the folder and rename it to your {{theme_name}}
For variables and more infos about each template please look into the wiki for that widget

Edit the index.hmtl and replace the template name "default" to {{theme_name}} you want
```js 
// General Variables
var settings = {
    "websocketURL": "ws://localhost:8080/",
    "template": "default",
```

### Folder structure

