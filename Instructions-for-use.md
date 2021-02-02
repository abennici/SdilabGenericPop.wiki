# Overview
**SdilabGenericPop** is a proposal of Shiny application interoperable with [OpenFairViewer](https://github.com/eblondel/OpenFairViewer) map viewer application, it uses OGC services to provide dataset and metadata and is based on a process of passing parameters through URL. This application allows a great plasticity and runs with many type of dataset and offers the possibility of being enhanced with content by the user. 

# Use
## Module connection
### Provided modules
Defaults modules can be connected by declaring them in the url with the `panel` parameter. To connecte more of one module you must separated them by `+`.  e.g. `panel = line + bar`.

The `xxx.title` parameter (‘xxx’ corresponds to the name of the module declared in panel) is mandatory and indicates the name to display for the module tab.