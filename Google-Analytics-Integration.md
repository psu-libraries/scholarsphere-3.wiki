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

* 6/2/2014 - Joshua Solt(jls1058)
* 6/11/2014 - Joshua Solt(jls1058)
* 6/17/2014 - Joshua Solt(jls1058)
* 6/30/2014 - Joshua Solt(jls1058)
* 7/8/2014 - Joshua Solt(jls1058)
* 7/22/2014 - Joshua Solt(jls1058)
* 7/29/2014 - Joshua Solt(jls1058)
* 8/5/2014 - Joshua Solt(jls1058)
* 8/19/2014 - Joshua Solt (jls1058)
* 12/4/2014 - Joshua Solt (jls1058)
* 1/15/2015 - Joshua Solt (jls1058)
* 2/5/2015 - Joshua Solt (jls1058)
* 2/24/2015 - Joshua Solt (jls1058)
* 3/10/2015 - Joshua Solt (jls1058)
* 3/25/2015 - Joshua Solt (jls1058)
* 4/2/2015 - Carolyn Cole (cam156)
* 4/8/2015 - Joshua Solt (jls1058)
* 4/11/2015 - Dan Coughlin (dmc186)
* 7/1/2015   - Carolyn Cole (cam156)
* 7/13/2015   - Carolyn Cole (cam156)
* 8/07/2015 - Carolyn Cole (cam156)
* 9/16/2015 - Nick Yingling (nty5001)
* 9/30/2015 - Nick Yingling (nty5001)
* 12/9/2015 - Nick Yingling (nty5001)