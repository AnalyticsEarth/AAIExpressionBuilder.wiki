# Files for each new method
1. Entry in wizardList.js
1. JSON config file in wizards folder
1. Visualization template in templates folder

## Entry in wizardList.js
    {
        index:0,
        name:'Hello World',
        status:'live',
        config:'helloworld'
    }
* **index:** The index should be a sequential number within the config file
* **name:** The name of the Advanced Analytics function as displayed in the selection drop down
* **status:** The status of the function, either `live` or `beta`, only `live` functions are displayed by default in the extension without changing the settings in the properties panel
* **config:** The name of the config JSON file stored within the wizards folder
