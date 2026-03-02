In this section, we will go through the necessary minimum metadata fields for a GBIF upload (from the VBP/INBO point of view). 
This is based on the [inbo/datapublication wiki](https://github.com/inbo/data-publication/wiki). 

## Metadata  #

 ###  Basic metadata    #



- Title
Keep it short and descriptive.
_Example: Bat observations in the Antwerp forts, 2015-2017_

- Short Name
The shortname is used to reference the dataset on the IPT or GitHub = it is part of the URL. It should be lowercase, hyphenated and stable. 
It cannot be changed once the dataset is created. For occurrence datasets, the shortname generally starts with the name of the originating database, so datasets of the same origin appear together (meetnetten-, vis-, inboveg-, ...). 
The shortname always ends with the dataset type (-occurrences or -checklist). The use of -events has been discontinued, because datasets might change format (Occurrence Core vs Event Core).  
_Example_  
watervogels-Bruges2017-occurrences     = db + occurrences  
vis-inland-zoetwater-occurrences       = db + subset + occurrences  
meetnetten-amfibieen-fuiken-occurrences  = db + subset + subset + occurrences  
alien-fishes-checklist                   = topic + checklist  

- Publishing Organization  
This is set in the IPT when registering the dataset and cannot be changed later. Please ensure you are publishing through the INBO IPT if you wish the publisher to be set at INBO.  

- Type
This is set in the IPT when you create a dataset and cannot be changed later.  
The three types are [Occurrence](https://ipt.gbif.org/manual/en/ipt/latest/occurrence-data), Sampling Event and Checklist.  

 ### Contacts  #

 ### Coverage and keywords  #

 ### Project data  #

 ### Sampling methods  #

 ### Citations  #

 ### Additional metadata  #


## Data guidelines  #

 ###  Data guidelines for record level terms  #

 ###  Data guidelines for occurrences  #

 ###  Data guidelines for checklists  #

 ###  Data guidelines for sampling events  #
