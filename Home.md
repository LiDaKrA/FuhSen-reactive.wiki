# Welcome to the FuhSen wiki!

This wiki contains detailed information about the architecture and design of FuhSen as well as useful information to contribute, reuse and extend the engine.

## 1. FuhSen architecture
As the image below shows, FuhSen implements a three-layer architecture: a) A faceted browsing UI. b) An RDF-based
search engine and c) An RDF-wrapper layer.

![FuhSen 's architecture](https://cloud.githubusercontent.com/assets/4923203/15185235/476ab1c8-1766-11e6-8336-85c839f233d9.png)

FuhSen uses Linked Data as a core technology. Therefore, FuhSen uses the OntoFuhSen vocabulary in all the three layers. Exploiting the advantages of Linked Data technologies.

### 1.1. Faceted Browsing UI.
### 1.2. RDF-based Search Engine.
### 1.3. RDF Wrappers.
This layer contains a collection of RDF-Wrapper classes that connects to the data sources connected to FuhSen, Each RDF-Wrapper send the keyword query to the data source search service and transform the results into OntoFuhSen vocabulary.

[Read more..](/LiDaKrA/FuhSen-reactive/wiki/RDF-Wrappers)

## 2. FuhSen reusability

### 2.1. Replacing the User Interface.
### 2.2. Replacing the Knowledge Domain.
### 2.3. Adding/Changing/Removing a micro-task service.
### 2.4. Add/Removing a data source.