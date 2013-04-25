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

## What is a batch?
1.  List of pids
    ** Next two lines are implemented in batch method & button_for_add_to_batch, link_for_add_to_batch
1.  Currently stored in session[:batch_document pids]
1.  future:  listed in POST params

##BatchController Actions  
**Hydra::Collections::AcceptsBatches**  
**Hydra::Collections::AcceptsPersistedBatches** - not supported  
1. **Deprecated:** add, clear, remove, destroy  
1. **Javascript:** add, clear, remove, add all  
1. **Controller:** filter_for_access (variable access type), get/set batch, check_for_emtpy  

* What are the generic things you want to do with batches?
* What behaviors are task-specific?  Which are likely to be overridden?
** ie. filter_docs_with_access! will sometimes filter for :edit access, other times will filter for :show access, etc.
