# RNC Chart catalog format

```xml
<?xml version="1.0"?>
<RncProductCatalogChartCatalogs>
  <Header>
    <title>Netherland OSM RNC Charts</title>          <!-- Some descriptive name for the catalog -->
    <date_created>2016-04-06</date_created>           <!-- Catalog creation date --> 
    <time_created>01:12:32</time_created>             <!-- Catalog creation time -->
    <date_valid>2016-04-06</date_valid>               <!-- Catalog valid from date (Usually same as creation date) -->
    <time_valid>01:12:32</time_valid>                 <!-- Catalog valid from time (Usually same as creation time) -->
    <dt_valid>2016-04-06T01:12:32Z</dt_valid>         <!-- Catalog valid from date and time in ISO format -->
    <ref_spec>Subset of NOAA Rnc Product Catalog Technical Specifications</ref_spec>
    <ref_spec_vers>1.0</ref_spec_vers>
    <s62AgencyCode>0</s62AgencyCode>
  </Header>
  <chart> <!-- A chart, the ZIP file can contain any number of files -->
    <number>1</number>                                <!-- Chart number, can contain also letters. Must be unique in the catalog. -->
    <title>Name of the chart 1</title>                <!-- Descriptive name of the chart -->
    <format>Sailing Chart, International Chart</format> <!-- For our purpose a constant -->
    <zipfile_location>http://www.example.com/charts/1.zip</zipfile_location> <!-- Download URL for the chart -->
    <zipfile_datetime>20160406_000000</zipfile_datetime> <!-- Timestamp of the ZIP file creation in YYYYMMDD_HHMMSS format -->
    <zipfile_datetime_iso8601>2016-04-06T00:00:00Z</zipfile_datetime_iso8601> <!-- Timestamp of the ZIP file creation in ISO format -->
  </chart>
  <chart> <!-- Another chart -->
    <number>2</number>
    <title>Name of the chart 2</title>
    <format>Sailing Chart, International Chart</format>
    <zipfile_location>http://www.example.com/charts/2.zip</zipfile_location>
    <zipfile_datetime>20160406_000000</zipfile_datetime>
    <zipfile_datetime_iso8601>2016-04-06T00:00:00Z</zipfile_datetime_iso8601>
  </chart>
  ....
</RncProductCatalogChartCatalogs>
```