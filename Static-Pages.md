**All static pages work whether logged in or not**

* Select the *About* page by clicking the About link on the top right of the page
  * Test all hyperlinks throughout the text on the page to confirm they are working
* Select the *Help* page by clicking the Help link on the top right of the page
  * Test all hyperlinks throughout the text on the page to confirm they are working
* Select the *Contact* page by clicking the Contact link on the top right of the page
  * Test all hyperlinks on the page to confirm they are working
  * Test the Contact Form, fill in all fields:
    * Select an Issue Type
    * Enter your name
      * if you are logged in this should be filled in automatically
    * Enter your email
      * if you are logged in this should be filled in automatically
    * Enter a subject
    * Enter a message
    * Click the ReCAPTCHA box
    * Click Send
  * Test the Contact Form ReCAPTCHA:
    * Do as above, but **do not** check the ReCAPTCHA box
    * Click Send
    * Verify you are redirected back to the form with the flash message: _reCAPTCHA verification failed, please try again._
* Once sent you will (as tester) receive two emails & a Jira ticket should be created:
  1. Thank you for contacting us
  1. ‘ScholarSphere Contact Form’ copy of form submitted.
  1. https://servicedesk.css.psu.edu/browse/SCHSPHERE-2044?jql=project%20%3D%20SCHSPHERE
* Test all links in the footer:
  * ScholarSphere
  * version - **Note:** Verify the version is correct and update the page if needed
  * Penn State
  * University Libraries
  * Information Technology Services
  * Accessibility

## Known Issues
* https://github.com/psu-stewardship/scholarsphere/issues/1175
* https://github.com/psu-stewardship/scholarsphere/issues/1396

## Last Tested:

* 01/11/2016 - Adam Wead
* 01/12/2016 - Adam Wead (staging)
* 01/14/2016 - Adam Wead (production)
* 01/26/2016 - Nick Yingling
* 02/22/2016 - Adam Wead
* 04/07/2016 - Nick Yingling
* 05/20/2016 - Carolyn Cole
* 06/13/2016 - M.Tribone (staging)
* 04/05/2017 - Carolyn Cole (ss-new-qa)
* 04/26/2017 - M.Tribone (QA Libraries)
* 05/01/2017 - M.Tribone (ss-new-stage)
* 05/23/2017 - Carolyn Cole (ss-stage-new)
* 05/30/2017 - Adam Wead (ss-qa-new)
* 05/31/2017 - pke (ss-prod-new)
* 06/06/2017 - jkc103 (ss-prod-new)
* 08/22/2017 - Kieran Etienne (stage)
* 09/21/2017 - Adam Wead (qa)
* 11/16/2017 - Kieran Etienne (qa)
* 01/23/2018 - M.Tribone (stage-libraries)
* 02/21/2018 - Kieran Etienne (stage)
* 04/05/2018 - Adam Wead - 3.4 (qa)
* 06/15/2018 - M.Tribone - 3.5 (qa)
* 09/21/2018 - M.Tribone - 3.6 (qa)
* 10/30/2018 - Adam Wead - migration

Return to [[Testing Scripts]]