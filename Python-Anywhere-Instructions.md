### Things to know for python anywhere deployment:

* To re-deploy code to pythonanywhere.com, go to the files tab on the site. Delete the 'Brogrammers' folder, then open up a bash script from the 'consoles' tab and open either a new or existing console.
* From the console, run `git clone https://github.com/skatt621/Brogrammers.git`, which will clone the newest version of the master branch to python anywhere
* Still in the console, run `cd ~/Brogrammers/check_hunters` and run `pip3.6 install -r requirements.txt` (Some notes on this: I'm actually not sure if it's supposed to be pip3 or pip3.6, you may want to try both. Also, ignore any virtual environment handling, since our app has a monopoly on this server, there's really no need for a virtual environment)
* run `python3 manage.py collectstatic` to place all of the static files in a central location where pythonanywhere will look
* run `python3 manage.py createsuperuser` and enter a username, email and password to create a Test User. Create the User with the information written on the Slack page.
* download the 'db.sqlite' file from the sharepoint site and upload it to the python anywhere site into the check hunters folder using the upload file option. 

