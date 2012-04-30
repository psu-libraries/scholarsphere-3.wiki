# Brainstorming

## Development

* performance testing and enhancement ([#SCM-643](https://scm.dlt.psu.edu/issues/643))
* selective code review
* modeling of aggregate relationships on the back end
* upload workflow support
* evaluation of test coverage, including spec and features
* asynchronous job creation for auditing and upload ([#SCM-662](https://scm.dlt.psu.edu/issues/662))
* auditing
* final UI enhancements ([#SCM-616](https://scm.dlt.psu.edu/issues/616))
* user page for a profile and public files
* zip file mixin (batch file expansion) ([#SCM-570](https://scm.dlt.psu.edu/issues/570))
* RSS/Atom ([#SCM-699](https://scm.dlt.psu.edu/issues/699))
* authentication ([#SCM-556](https://scm.dlt.psu.edu/issues/556))
* authorization with UMGs and LDAP
* versioning
* usage stats
* stats on a persons files (num objects, size)
* upload ui to have drag and drop and folder upload

## _Operations is your friend..._

* Solr tuning and configuration ([#SCM-642](https://scm.dlt.psu.edu/issues/642))
* Fedora tuning and configuration ([#SCM-593](https://scm.dlt.psu.edu/issues/593), [#SCM-641](https://scm.dlt.psu.edu/issues/641))
* What namespaces and pids need to be changed in fedora?
* Has anyone made a fully BC system?
    * load balanced HHs?
    * fedora failover?
    * solr failover?
* Any tweaks to improve performance for tomcat?
    * fedora?
    * solr?
* can two heads simultaneous write to mysql?
    * fedora?
    * solr?
* Which is suggested database for HH?* 
    * fedora?
* How to change the backend storage for fedora?
    * solr?
* What is best fedora backend storage option? (akubra, etc)
* What security considerations for fedora?
    * solr?
* What files to secure in HH?
* What are the best methods/tests to monitor HH in nagios?
    * fedora?
    * solr?
* How to recover from a failed solr?
* How to recover from a failed fedora?
* Best log settings for fedora?
* Best log settings for solr?

## _Random security Q_

* How to lock out all but admins (in maintenance mode)?
* how to do clamav? (scan on ingest)
* how to do pii? (scan fedora FS)
* Are all input variables validated before using?
* Can all warning messages, failures, and bomb outs not be displayed on the screen (in production)?
* rails security and code in github - what files do we need to worry about pushing up there

