### Things to know for python anywhere deployment:

* To re-deploy code to pythonanywhere.com, go to the consoles tab on the site. Either open a new console or open a pre-existing one. Run `cd ~`, then `./deploy.sh`. This script will update the repository with the latest code from the github repo, pulling in any changes to dependencies or static files along the way. 
* Once this command is run, go to the files tab and make sure that the db3.sqlite file still exists on the site in the check_hunters folder. 
* After doing this, go to the web tab and click the green button entitled "Reload thecheckhunters.pythonanywhere.com"... this will restart the server to ensure that all of the changes have taken effect.
* If any problems are encountered, the most likely cause is a merge conflict between the code on python anywhere and the code in the repository. If this happens, consult the team to see what the issue is.
