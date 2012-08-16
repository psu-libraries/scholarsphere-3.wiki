Pull these back from Solr in JSON form as follows:

`http://solrhost:solrport/solrpath/terms?terms.fl=depositor_t&terms.sort=index&terms.limit=5000&wt=json&omitHeader=true`

More here: http://wiki.apache.org/solr/TermsComponent/