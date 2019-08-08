# Testing the Home Page

## Test Script

* Navigate to the Home Page

  ### Not Logged In

  * I should not see edit buttons 
  * I should see Marketing text, Featured Works, Recent Additions, Featured Researcher

    #### Marketing Text
      
      * Text should be white with a teal background and contain information

    #### Featured Works

      * Should be a list of works in the repository
      * Be able to click on an item and go to show page

    #### Recent Additions

      * should be a list of items most recently added to the repository
      * Be able to click on an item and go to show page

    #### Featured Researcher

      * should see text about a researcher
      * should be able to click on "view other featured..." and see a list of researchers

  ### Logged In As administrator

  * I should see Edit buttons

    #### Marketing Text
      
      * Text should be white with a teal background and contain information
      * should have edit button
      * clicking edit button should bring up editor
      * changing and saving text in editor should change text

    #### Featured Items

      * Should be a list of items in the repository
      * should be able to drag and drop item in the list to reposition

    #### Recent Items

      * should be a list of items most recently added to the repository
      * Be able to click on an item and go to show page

    #### Featured Researcher

      * should see text about a researcher
      * should be able to edit the researcher and change the text
      * should be able to create a new researcher
      * should be able to click on "view other featured..." and see the old researcher and the new researcher

## Known Issues

* https://github.com/psu-stewardship/scholarsphere/issues/228

## Last Tested

* 01/11/2016 - Adam Wead
* 01/12/2016 - Adam Wead (staging)
* 01/14/2016 - Adam Wead (production)
* 01/26/2016 - Nick Yingling
* 02/22/2016 - Adam Wead
* 04/07/2016 - Nick Yingling
* 05/19/2016 - Carolyn Cole
* 06/13/2016 - M.Tribone (staging)
* 08/04/2016 - Carolyn Cole (local machine sufia 7)
* 04/05/2017 - Carolyn Cole (ss-new-qa)
* 05/01/2017 - M.Tribone (ss-new-stage)
* 05/23/2017 - Carolyn Cole (ss-new-stage)
* 05/30/2017 - awead (ss-new-qa)
* 05/31/2017 - pke (ss-new-prod)
* 06/06/2017 - Justin Patterson (ss-new-prod)
* 08/22/2017 - Kieran Etienne (stage)
* 09/21/2017 - M.Tribone - 3.1 (qa-libraries)
* 11/16/2017 - Kieran Etienne (ss.qa)
* 01/23/2017 - M.Tribone (stage-libraries)
* 02/21/2018 - Kieran Etienne (stage)
* 04/05/2018 - Adam Wead - 3.4 (qa)
* 06/15/2018 - M.Tribone - 3.5 (qa)
* 09/05/2018 - M.Tribone - 3.6 (dce)
* 09/21/2018 - M.Tribone - 3.6 (qa)
* 10/30/2018 - Adam Wead - migration
* 03/01/2019 - Adam Wead - 3.7 (qa)
* 05/10/2019 - M.Tribone - 3.8 (qa)
* 08/08/2019 - Adam Wead - 3.9 (qa)

Return to [[Testing Scripts]]