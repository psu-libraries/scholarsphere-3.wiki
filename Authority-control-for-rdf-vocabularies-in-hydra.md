TODOs
-----------------------
 * <strike>Only one authority per term (for now)</strike>
 * <strike>Harvest LCSH</strike>
 * <strike>Cut fixtures for deployment & subset for testing</strike>
 * <strike>Specs</strike>
 * <strike>Rebase/merge w/ master</strike>

Components
-----------------------
 * Harvest vocabularies (& map in appropriately) -- Rake task + model(s) in Gamma
 * Associate vocabularies with terms -- Hook in RDFDatastream impl in Gamma
 * Provide lookups from label to URI -- Model(s) in Gamma
 * Search via label -- Model(s) in Gamma
 * Hook search to JSON endpoint for UI integration -- Route/Controller/Model(s) in Gamma

Vocabularies to harvest
-----------------------
 * Subject: DBpedia, LCSH
 * Coverage (geographic): Geonames
 * Language: Lexvo
 * Type/Genre: LC Genre/Form terms
 * Creator: LC Name Authority File