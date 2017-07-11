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

## JSON config file
    {
      "index":0,
      "name":"Hello World",
      "status":"live",
      "parameters":[
        {
          "index":0,
          "type":"fieldselect",
          "tag":"$numeric",
          "includeinfunction":true,
          "scriptid":"numeric1",
          "name":"Numeric Field"
        }
      ],
      "templates":[
        {
          "id":"0",
          "name":"Hello World",
          "type":"Measure",
          "description":"Sample R expressions built using R Wizard",
          "scriptType":"R",
          "qlikfunction":"R.ScriptAggr",
          "rscript":"sum(na.omit(q$##<numeric1>##))"
        }
      ],
      "viz":[
        {
          "id":"0",
          "type":"kpi",
          "vizicon":"kpi",
          "title":"R Calculated Sum - KPI",
          "description":"KPI Object containing an R aggregation of the source data",
          "replacements":[
            {
              "template":"0",
              "path":"qHyperCubeDef.qMeasures[0]",
              "key":"qLibraryId"
            }
          ]
        }
      ],
      "variables":[
        {
           "id":"0",
           "name":"Number of Clusters",
           "description":"The number of clusters used",
           "definition":"4"
        }
      ]
    }

## Level 1
* index
* name
* status
* parameters
* templates
* viz
* variables

## Level 2 - Parameters
Each parameter in the parameters array can contain the following possible entries:
* **index**
    * The sequential index for the parameter
* **type**
    * The type of parameter, options are:
        * `fieldselect` - Selection dropdown with fields from data model listed
* **tag** - _optional_
    * The Qlik Sense data model tag type upon which to use as a filter for the field list (this filter can be switched off in the extension properties)
* **includeagg** - _optional_
    * boolean value to indicate whether the aggregation functions should be offered when completing this parameter
* **includedateagg** - _optional_
    * boolean value to indicate whether this is a date field and that the selection box to indicate which level of detail the data is at should be displayed
* **includeinfunction**
    * boolean value to indicate whether this parameter should be included in the R data frame 
* **scriptid**
    * The name of the field used when replacing this parameter in the template. This name also needs to be used as the R data frame column name so should be R safe.
* **name**
    * The name for the parameter when displayed in the UI
* **hint** - _optional_
    * Text to display on screen to aid with the completion of this parameter
* **array**
    * Whether or not the input parameter should be displayed as a multi entry. When true the + icon will be available to add additional components
* **arrayItemDefaults**
    * A dictionary of default values which should be applied when a new field parameter is added
* **scriptisformula**
    * Whether the parameter is used to define a R formula such as the ones used in regression functions

## Level 2 - Templates


## Level 2 - Visualizations

## Level 2 - Variables