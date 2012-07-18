This document is a quick explanation on how to add facets to Hydra.  If you wanted to remove an existing facet, then you would remove it from the two places mentioned in this document.

1. Edit the Blacklight config within the controller you want changed, e.g., app/controllers/catalog_controller.rb.
For example, if we wanted to add subject from the generic file model to the catalog controller, we'd add the name of the facetable field.
```ruby
config.add_facet_field "generic_file__subject_facet", :label => "Subject", :limit => 5
```

2a. Edit the model for Solrizing RDF datastreams: app/models/datastreams/generic_file_rdf_datastream.rb
Now, we need to make sure subject is considered facetable (and in this case, searchable, displayable, and sortable) in the model for Solr.  
```ruby
map.subject(:in => RDF::DC) do |index|
  index.as :searchable, :facetable, :displayable, :sortable
end
```

2b. Edit the model for Solrizing OM datastreams: app/models/datastreams/fits_datastream.rb
If we wanted to make sure file_size was facetable, we would edit the former term section:
```ruby
 t.fileinfo {
        t.file_size(:path=>"size", :index_as=>[:facetable])
 }
```
3. Restart the rails server.