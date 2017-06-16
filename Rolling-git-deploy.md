1. To do a rolling deploy when you are ready

  **Command must be run in sequence.  Do not run them at the same time**

  ** for each host here: https://github.com/psu-stewardship/scholarsphere/blob/develop/config/deploy/prod_new.rb#L17-L19 
     run:

   ```
   cap production  deploy BRANCH_NAME=master --hosts [server]
   ```
