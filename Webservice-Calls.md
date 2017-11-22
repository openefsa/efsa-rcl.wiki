![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)
# Webservice Calls
In this section, the webservice calls implemented in the EFSA-RCL are presented.

## GetDatasetList
It retrieves all the dataset related to the current user and to the selected data collection.
#### Usage
    GetDatasetList req= new GetDatasetList("dataCollectionCode");
    DatasetList<Dataset> datasets = req.getList();

## GetDataset
It retrieves a specific dataset given its dataset id.
#### Usage
    GetDataset req = new GetDataset(id);
    File file = req.getDatasetFile();  // handle to the downloaded .xml file

## GetFile
Get an xsd file from DCF given its resource id.
#### Usage
    GetXsdFile req = new GetXsdFile(id);
    Document xsdFile = req.getFile();  // xml document