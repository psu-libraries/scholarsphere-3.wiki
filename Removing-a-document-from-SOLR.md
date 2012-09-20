To remove a document from SOLR (only not fedora) you can use the REST API via curl.

You must first remove and then commit the removal.

1) Remove:
`curl 'http://ssprod-vip.dlt.psu.edu:7979/SSprodSolr/core1/update?commit=true' -d '<delete><id>scholarsphere:_youridhere_</id></delete>'
`


2) Commit:

`curl 'http://ssprod-vip.dlt.psu.edu:7979/SSprodSolr/core1/update?commit=true' -d '<commit/>'
`

See more about the solr interface here: http://wiki.apache.org/solr/UpdateXmlMessages