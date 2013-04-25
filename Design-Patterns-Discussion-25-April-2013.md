1. Use of @generic_file in partials
1. Rendering different types of doument in BL results
-- common metadata fields, core fields
1. date_uploaded & date_modified
1. Agile horizon  for/collections
1. "Shopping Cart"
1. helpers: where to put them, what to name them
1. solarization callbacks


# "Shopping Cart"

Moving "batch" functionality & methods into hydra-collections
`#all`
`#destroy_collection`  (batch delete)
`#after_destroy_collection`
`#check_for_empty?`
… plus all the private methods …
`#batch`
`#batch=`
`#clear_batch`

* What is a batch?
* What are the generic things you want to do with batches?
  clear batch
  check for empty
  filter docs with access
* What behaviors are task-specific?  Which are likely to be overridden?
** ie. filter_docs_with_access! will sometimes filter for :edit access, other times will filter for :show access, etc.
