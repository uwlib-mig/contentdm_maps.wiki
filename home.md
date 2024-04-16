# HTML MAP overview
🚧🚧🚧

### File names
**XML MAP source documents**  
- Use the CONTENTdm collection's alias as the file name.\* 

**HTML MAPs**  
- Use the CONTENTdm collection's alias as the file name.\*

\* *For further information about collection aliases in CONTENTdm see OCLC online documentation > [Collections](https://help.oclc.org/Metadata_Services/CONTENTdm/CONTENTdm_Administration/Server_Administration/010Collections); for a list of collection aliases see [json/collection_list.json](https://github.com/uwlib-mig/schemasProject/blob/main/json/collection_list.json)*

## HTML structure > `@id` values and construction
- `top`: Map title and top-of-page content
- `toc`: Table of contents
- `all-list`: Combined property list
- `config`: Field configuration details section, within section property config details tables:
    - `concat($uid, '-config')`: Property configuration details
- `@id` construction using `xml_map` values (XPath) 
    - MAP guidance sections by `cdmm:genre_form`\*, `cdmm:cdm_object_type`\*\*: `concat(translate(cdmm:genre_form, '\', ''), '-', cdmm:cdm_object_type, '-guidance')`, within sections property guidance tables:
        - Property guidance for compound objects, standalone items: `concat($uid, '-', translate(cdmm:genre_form, '\', ''), '-', cdmm:cdm_object_type, '-guidance')`
        - Property guidance for compound-object items: `concat($uid, '-', translate(cdmm:genre_form, '\', ''), '-co_item-guidance')`

\* *`cdmm:genre_form` is defined in schemas_project/xsd/[genre_form.xsd](https://github.com/uwlib-mig/schemasProject/blob/main/xsd/genre_form.xsd) as `genre_form_type`*  
\*\* *`cdmm:cdm_object_type`* is defined in contentdm_maps/xsd/[xml_maps.xsd](https://github.com/uwlib-mig/contentdm_maps/blob/main/xsd/xml_map.xsd) as `map_structure_cdm_object_type_type`*
