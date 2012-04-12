**TODO**: Edit this document to be more about how to make use of RDF vocabs (how to harvest, how to associate, how to lookup, the JSON API, fixtures)

Assumptions
-----------
 * Only one authority per term for now.  Technically there's nothing preventing associating multiple authorities with a term, but there's no straightforward way to pull back results from multiple vocabs -- do you sort alpha?  Do you return n results per vocab?  For this reason, it might be worth moving authorities out of the RDBMS and into Solr (to take advantage of its relevance ranking) in a future release.
 * Authorities have been downloaded to local disk already to avoid the performance penalty of interactively downloading a possibly multi-GB file.

Components
-----------------------
 * Harvest vocabularies (& map in appropriately) -- Rake task + model(s) in ScholarSphere
 * Associate vocabularies with terms -- Hook in RDFDatastream impl in ScholarSphere
 * Provide lookups from label to URI -- Model(s) in ScholarSphere
 * Search via label -- Model(s) in ScholarSphere
 * Hook search to JSON endpoint for UI integration -- Route/Controller/Model(s) in ScholarSphere

Vocabularies that can be harvested
----------------------------------
 * Subject: DBpedia, LCSH
 * Coverage (geographic): Geonames
 * Language: Lexvo
 * Type/Genre: LC Genre/Form terms
 * Creator: LC Name Authority File

How to harvest *other* vocabularies
-----------------------------------
