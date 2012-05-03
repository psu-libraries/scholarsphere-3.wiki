# Brainstorming

## Development

* performance testing and enhancement ([#SCM-643](https://scm.dlt.psu.edu/issues/643))
* versioning
* auditing
* usage stats - how to interact with google analytics
* display media content (image/audio/video)
* selective code review
    * evaluation of test coverage, including spec and features
* authentication ([#SCM-556](https://scm.dlt.psu.edu/issues/556))
* authorization with UMGs and LDAP
* more vocabularies for ingest

***

* RSS/Atom ([#SCM-699](https://scm.dlt.psu.edu/issues/699))
* modeling of aggregate relationships on the back end
* zip file mixin (batch file expansion) ([#SCM-570](https://scm.dlt.psu.edu/issues/570))
* upload workflow support
* asynchronous job creation for auditing and upload ([#SCM-662](https://scm.dlt.psu.edu/issues/662))
* final UI enhancements ([#SCM-616](https://scm.dlt.psu.edu/issues/616))
* user page for a profile and public files
* stats on a persons files (num objects, size, num images, num videos, num audio)

## _Operations is your friend..._

* installing scholarshpere-jetty
   * best method?
   * how to convert solr 1.4.1 configs to 3.5. any gotchas?
* Solr tuning and configuration ([#SCM-642](https://scm.dlt.psu.edu/issues/642))
* Fedora tuning and configuration ([#SCM-593](https://scm.dlt.psu.edu/issues/593), [#SCM-641](https://scm.dlt.psu.edu/issues/641))
* What namespaces and pids need to be changed in fedora?
* Has anyone made a fully BC/DR (business continuity/disaster recovery) system?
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
