> ⚠ This is a work in progress and is not implemented in any release yet ⚠

## What are themes?
In every widget, you will find a theme folder with a default theme.
Duplicate the folder and rename it to your {{theme_name}}
For variables and more info about each template please look into the wiki for that widget

Edit the index.html and replace the template name "default" to {{theme_name}} you want
```js 
// General Variables
var settings = {
    "websocketURL": "ws://localhost:8080/",
    "template": "{{theme_name}}",
```

### Folder structure
{{theme_name}}
> template.html  
> css  
>> styles.css    
### Create your own theme
