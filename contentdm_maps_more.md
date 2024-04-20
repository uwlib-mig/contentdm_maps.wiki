# more notes: contentdm_maps
🚧 DRAFT DOCUMENTATION 🚧

The schemasProject and contentdm_maps repositories must be placed within the same directory in your filesystem.
```
| ...
| schemasProject/
| contentdm_maps/
| ...
```

## creating metadata guidance documents
Creating metadata guidance documents for publication at [uwlib-mig.github.io/contentdm_maps/](https://uwlib-mig.github.io/contentdm_maps/) requires:

- An XML MAP document, as defined by [xsd/xml_maps.xsd](https://github.com/uwlib-mig/contentdm_maps/blob/main/xsd/xml_map.xsd)
- Default or custom metadata-creation guidance, example values, and field configuration details entered in [schemasProject/properties-files](https://github.com/uwlib-mig/schemasProject/tree/main/properties-files), each corresponding to a metadata field which will be implemented for the collection.
- The stylesheet **xml_map_properties_files_to_html.xsl** and stylesheets from [contentdm_maps](https://github.com/uwlib-mig/contentdm_maps/tree/main/xsl) and [webviews](https://github.com/uwlib-cams/webviews/tree/master/xsl) which it includes. 

## xsd/xml_maps.xsd + xml/*

...how to do!?...
see also schema annotations
XML MAPs with file name `_[map name]-dd.xml` have not yet been updated to function with the workflow described here.



#### XML MAP document structure
contentdm_maps metadata guidance documents may be divided into sections to provide customized guidance for a variety of categories of resource. (...gotta be the same Cdm object type...)

**`genre_form`**  
- For each category 
- Select, or add and use, an enumeration from schemasProject/xsd/genre_form.xsd to identify each distinct guidance section in your MAP
- Indicate how ea

**`exclude_for_genre_form` / `exclude_for_co`**  
- Specify by 'p-number'
- Order does not matter
- Validated by regex
    - Required prefix for each p-number: '^'
    - Required suffix for each p-number: '$'
    - Required delimiter between each p-number: '|'

**`include_for_co_item`**  
- Specify by 'p-number'
- Order does not matter
- Validated by regex
    - Required prefix for each p-number: '^'
    - Required suffix for each p-number: '$'
    - Required delimiter between each p-number: '|'

## xsl/properties_in_xml_map.xsl
*May be helpful when editing XML map `exclude_for_co`, `exclude_for_genre_form`, and `include_for_co_items` element values, see guidance for XML MAPs > `exclude_for_co`, `exclude_for_genre_form`, and `include_for_co_items` elements.*

## xsl/xml_map_properties_files_to_html.xsl
- This stylesheet includes 
    - xsl/functions.xsl
    - https://uwlib-cams.github.io/webviews/xsl/CC0-footer.xsl
    - https://uwlib-cams.github.io/webviews/xsl/index-backlink.xsl
- - Configure transformation scenario for xsl/cdm_aliases_to_schema.xsl in Oxygen 'Edit scenario' as follows:
    - XSLT > XML URL = `${currentFileURL}`
    - XSLT > XSL URL = `${currentFileURL}`
    - Parameters > xml_map_filename = (filename of XML MAP for a given collection alias, including `.xml` file extension, for example, `becker.xml`)