 **_All URLS are relative to the server in this test_**
* Connect to https://scholarsphere-qa.libraries.psu.edu/
  * **Do NOT log in**
* Edit the URL to add admin/queues
 * You should see:  Page Not Found
* Edit the URL to be admin/stats
 * You should see - WebAccess Login Screen
* 'Log in' using the login screen
* Edit the URL to add admin/queues
  * You should see:  a lists of queues including audit, batch update ...
* Edit the URL to be admin/stats
  * You should see:  Error Page until stats are fixed

## Known Issues

* https://github.com/psu-stewardship/scholarsphere/issues/889

## Last tested

* 01/11/2016 - Adam Wead
* 01/12/2016 - Adam Wead (staging)
* 01/14/2016 - Adam Wead (production)
* 01/26/2016 - Nick Yingling
* 02/22/2016 - Adam Wead
* 04/07/2016 - Nick Yingling
* 05/19/2016 - Carolyn Cole
* 06/13/2016 - M.Tribone (staging)
* 08/04/2016 - Carolyn Cole (local Sufia 7)
* 04/05/2017 - Carolyn Cole (ss-new-qa)
* 05/01/2017 - M.Tribone (ss-new-stage)
* 05/23/2017 - Carolyn Cole (ss-stage-new)
* 05/30/2017 - Adam Wead (ss-qa-new)
* 05/31/2017 - pke (ss-prod-new)
* 06/06/2017 - jkc103 (ss-prod-new)
* 08/22/2017 - Kieran Etienne (stage)
* 09/21/2017 - Adam Wead (qa)
* 11/16/2017 - Kieran Etienne (qa)
* 01/23/2018 - M.Tribone (stage-libraries)
* 02/21/2018 - Kieran Etienne (stage) SEE #1175
* 04/05/2018 - Adam Wead - 3.4 (qa)
* 06/15/2018 - M.Tribone - 3.5 (qa)
* 09/05/2018 - M.Tribone - 3.6 (dce)
* 09/21/2018 - M.Tribone - 3.6 (qa)
* 10/30/2018 - Adam Wead - migration
* 03/01/2019 - Adam Wead - 3.7 (qa)

Return to [[Testing Scripts]]