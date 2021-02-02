# Overview
**SdilabGenericPop** is a proposal of Shiny application interoperable with [OpenFairViewer](https://github.com/eblondel/OpenFairViewer) map viewer application, it uses OGC services to provide dataset and metadata and is based on a process of passing parameters through URL. This application allows a great plasticity and runs with many type of dataset and offers the possibility of being enhanced with content by the user. 

# Guideline
## Module connection
### Provided modules
Defaults modules can be connected by declaring them in the **url** with the `panel` parameter. To connecte more of one module you must separated them by `+`.  **e.g.** `panel = line + bar`.

The `xxx.title` parameter (‘**xxx**’ corresponds to the name of the module declared in panel) is mandatory and indicates the name to display for the module tab.

### Additional Modules
Users have the possibility to connect own modules.
The declaration of personal module is the same as provided modules with parameters : `panel` and `xxx.title` but a addition parameter must be decared : `xxx.script`. 
This `script` parameter can refer to a local path (only for local use) or an url link.
**e.g.** `mymodule.script = https: //xxx/mymodule.R` ; `mymodule.script = c: //xxx/mymodule.R`.

## Structure of module
### Global format
An template example of the minimal structure of module is provided in [remotes/mymodule.R](https://github.com/abennici/SdilabGenericPop/remotes/mymodule.R).
For each module, ui et server part must be name like `xxx_ui` et `xxx_server` (‘**xxx**’ corresponds to the name of the module declared in panel). 
**e.g.** `mymodule_ui` and `mymodule_server`.

### Connection between modules and access to data
The server part of the app passed three reactives objects to each connected module
- `data`, a reactive **dataframe** or **sf** object (if spatialized) with request dataset obtained by **dataConfig** module ;
- `dsd`, a reactive **dataframe** object with metadata information about attributes of dataset (column names, definition, type, units ...) obtained by **dataConfig** module;
- `query`, a reactive **list** include all parameters declared in the url. This method allows the capacity to use the url to pass some additionals parameters use by your own module. 



