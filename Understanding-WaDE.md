# Contents

1. [Background](#Background)
2. [Data Elements and XML Schema](#DB-Elements)
3. [Database Schema](#DB-Schema)
4. [Web Services](#Web-Services)

# Background<a name="Background"></a>
Within the WaDE framework, data are not transferred to a central repository, but instead remain within their state’s home IT environment or on a “cloud” application. 

<p align="center">
</img>
[[https://github.com/wadewswc/wade-postgresql/blob/master/wiki/System%20Architecture.PNG]]
</p>
<p align="center"><b>
Figure 1. Generalized System Architecture Diagram for States' In-House WaDE Applications
</b></p>
<p align="center">
</img>
[[https://github.com/wadewswc/wade-postgresql/blob/master/wiki/System%20Architecture%20Cloud.PNG]]
</p>
<p align="center"><b>
Figure 2. Generalized System Architecture Diagram for States' Cloud-based WaDE Applications
</b></p>

A listing of the data housed by each state is provided via a “Central Catalog.” Once the desired dataset is identified, the data are retrieved using web services and returned to the user in tables and charts, or the underlying XML can be automatically downloaded or pulled into models and spreadsheets.
***
# Data Elements and XML Schema for WaDE<a name="DB-Elements"></a>

## Data Elements
For a full list of data elements and the definitions for the data elements that will be exchanged as part of WaDE v0.2, click [here](http://www.westernstateswater.org/wp-content/uploads/2012/10/WaDE_Data_Dictionary_Printable_2016_Update-1.pdf).

## Data Exchange Template for WaDE Data Schema
[This](http://www.westernstateswater.org/wp-content/uploads/2012/10/WaDE_DET_v0.2_Oct2015.xlsx) document provides detailed information for each data element, in the order in which the data element falls within the schema, expected formats, and the XML name for each element.

### Data Exchange Template for GetCatalog
[This](http://www.westernstateswater.org/wp-content/uploads/2012/10/WaDE_GetCatalog_DET_v0.2_Oct2015.xlsx) document provides detailed information for each data element in the GetCatalog web service, in the order in which the data element falls within the GetCatalog schema, and the XML name for each element.

### Data Exchange Template for GetMethod
[This](http://www.westernstateswater.org/wp-content/uploads/2012/10/WaDE_GetMethods_DET_v0.2.xlsx) document provides detailed information for each data element in the GetMethod web service, in the order in which the data element falls within the GetCatalog schema, and the XML name for each element.

### Current Water Data Exchange XML Schema Definition
[This](http://www.westernstateswater.org/wp-content/uploads/2012/10/CreatedSchema_Oct2015.zip) is an .xsd (schema) file that defines the expected format of this XML data exchange. The schema is the XML representation of the WaDE DET template. This file requires an XML viewer, such as XMLpad which is available for free download [here](http://download.cnet.com/XmlPad/3000-7241_4-10252051.html).
***
# Database Schema<a name="DB-schema"></a>

## WaDE Database Entity Relationship Diagram (Summary/Aggregated Data). 
[This](http://www.westernstateswater.org/wp-content/uploads/2012/10/Summary-Data-ERD-Diagram.pdf) ERD shows the database schema for summarized/aggregated data that can be shared in WaDE. It omits all of the site-specific/detailed data tables, and various look-up tables for reoccurring data.

## WaDE Database Entity Relationship Diagram (Detailed/Site-Specific Data). 
[This](http://www.westernstateswater.org/wp-content/uploads/2012/10/Detailed-Data-ERD-Diagram.pdf) ERD shows the database schema for detailed/site-specific data that can be shared in WaDE. It omits all of the summary data tables, and various look-up tables for reoccurring data.

The ERD for both summary and site-specific data can be found [here](http://www.westernstateswater.org/wp-content/uploads/2012/10/WaDE_DB_No_Lookups.pdf). 
***
# Web Services<a name="Web-Services"></a>
##WADE FCD v0.2 Final Draft: 
[This](http://www.westernstateswater.org/wp-content/uploads/2012/10/WADE-FCD-v0.2-Final-Draft.pdf) document describes in detail and depth the exchange methods and components that a partner would need to implement to maintain compatible services and data as part of the WaDE data exchange, as well as how the users access and consume the data services.

