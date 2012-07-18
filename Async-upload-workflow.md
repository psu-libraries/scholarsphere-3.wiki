**This never needed to be implemented.  Consider this document deprecated.**

***

# Draft async upload workflow
## Main flow
*  User hits /files/new and sees upload widget
    * A Batch is created by GFC.new
*  User attaches one or more files and then clicks Upload button
    * The Add Files button is disabled
    * Widget hits GFC.create once per file
        * File is stuffed in a tempdir and an Ingest Job is delayed
* When all uploads are completed, widget triggers an event:
    * Create a new BatchStatus ActiveRecord object with the Batch id, an metadata_status of false, and a count of the # of files uploaded by the widget
    * Redirect to /batches/:batch_id/edit
    * Notify user that files are uploaded and are now being processed
* User adds metadata to the batch and when done clicks "Save"
* The BC.update method saves the metadata sets BatchStatus.metadata_status true and kicks off a Batch Describe Job 
* User is redirected to their dashboard, and is notified that their new files and metadata will be available soon

## Ingest Job
* Ingest job does the following asynchronously:
    * Instantiates a GF
    * Attaches file blob from tempdir to GF
    * Applies depositor metadata
    * Saves the GF, which triggers FITS, to_solr, batch part addition, and Fedora ingest
    * See [DJ Hooks](https://github.com/collectiveidea/delayed_job/blob/master/README.textile)
    * run a Batch Describe Job (Only has an effect if this is the last file uploaded and metadata has been added to the batch).

## Batch Describe Job
* Batch Describe job does the following asynchronously
    * Checks whether BatchStatus.count == Batch.find(:batch_id).part.count and BatchStatus.metadata_status true.  If not exit.
    * If counts line up and metadata_status, loop over GFs listed in Batch.find(:batch_id).part, instantiate GF using .find(), attach user-supplied metadata, save GF
