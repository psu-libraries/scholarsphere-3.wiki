Run the following steps on ss1 and ss2:

1. `sudo su - tomcat`

1. `cd scholarsphere/scholarsphere-staging`

1. `git fetch`

1. `git checkout release-#`

1. pull latest changes from release from origin 
    * git pull origin release-#

1. run the stagin deploy script 
    * ./script/deploy_staging.sh