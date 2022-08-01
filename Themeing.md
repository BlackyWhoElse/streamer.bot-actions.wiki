# Themeing your own design
> ⚠ This is work in progress and is not implemented in any release yet ⚠


In every widget you will find a theme folder with a default theme.
Duplicate the folder and rename it to your {{theme_name}}
For variables and more infos about each template please look into the wiki for that widget

Go into js/script.js and replace in line 30 the template name "default" to {{theme_name}}
```js 
// General Variables
var settings = {
    "websocketURL": "ws://localhost:8080/",
    "debug": false,
    "template": "default",
    "blacklist": {
```