* Go to the Home Page
* Open the source of the Home Page
  * find gaq
     * you should see javascript simmilar to below
     ```
     <!-- Google Analytics -->
<script type="text/javascript">
  var _gaq = _gaq || [];
  _gaq.push(['_setAccount', 'UA-33252017-3']);
  _gaq.push(['_trackPageview']);

  (function() {
    var ga = document.createElement('script'); ga.type = 'text/javascript'; ga.async = true;
    ga.src = ('https:' == document.location.protocol ? 'https://ssl' : 'http://www') + '.google-analytics.com/ga.js';
    var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(ga, s);
  })();
</script>
     ```
     * Check the value being set to 'setAccount' should match the machine below
        * 'scholarsphere-qa.dlt.psu.edu' => 'UA-33252017-3'
        * 'scholarsphere-demo.dlt.psu.edu' => 'UA-33252017-4'
        * 'scholarsphere.psu.edu' => 'UA-33252017-2'
     * If the account numbers match Google Analytics is setup properly.
 
## Last Tested

* 01/11/16 - Adam Wead