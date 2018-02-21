## Required Testing Scripts

These tests are required and should be run with every major, minor, or patch release.

* [[Upload from My Computer]]
* [[Upload from Cloud Providers]]
* [[File View, Edit, and Download]]
* [[Collections]]

## Additional Testing Scripts

These tests are only required for major releases or when a component in one of the tests has been changed.
These are always performed in conjunction with the required tests above.

* [[Test Home Page]]
* [[Google Analytics Integration]]
* [[Admin Pages]]
* [[Static Pages]]
* [[Facet Creation and Testing]]
* [[Unified Search]]
* [[Files Listing]]
* [[File Transfer]]
* [[Upload on Behalf of Another User]]
* [[Editing Multiple Works]]
* [[User Profile]]
* [[Dashboard]]
* [[Upload to SHARE Notify (Not working due to share API change no need to test)]]
* [[Test Zotero Connection]]

## Sanity Checks

A short list of tasks that can be run immediately after a new release is deployed to production. This is to check that the system is performing correctly, and assumes that the more thorough list of tests above has already been done in the other environments.

1. Create a work
1. Search, view the work and its contained file sets
1. Download its file
1. Create a collection
1. Add the work to the collection
1. Delete the work
1. Delete the collection