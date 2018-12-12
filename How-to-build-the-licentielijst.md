First download all files from the 'licentielijstmap' to a local directory and give it the same name.

Also acquire the Datatables plugin for jQuery together with the Editor-extension from: https://datatables.net/
Unpack the datables plugin to a folder DataTables inside the folder 'licentielijstmap'.
Unpack the Editor extension to a folder called Editor in the 'licentielijstmap'.

Upload the directory to a root map on your server.

Then execute the readersonline.sql script on your MySQL server. This will create a database called "readersonline". This database contains the tables ebookslijst, tijdschriftenlijst, uitgeverplatform with some sample data for a number of ebooks, journals and collectionplatforms.  Alsso there are two tables which are used for the login script: members and login_attemps. The file members contains the credentials of a test_user.

Supply the username and password for your MYSQL database in: licentielijstmap/Editor/lib/config.php

To secure the Edit-part of the website the loginscript on the followinng webiste is used:
https://www.wikihow.com/Create-a-Secure-Login-Script-in-PHP-and-MySQL
For the login script the database username and password must be filled in in the following script: licentielijstmap/licentielijsten/include/psl-config.php

After that you can login to the secured part with the follwong username/password combination:
* Username: test_gebruiker
* Email: test@bibliotheek.nl
* Password: Wachtwoord01

Please add a new user and delete the test account after first use!

For content we use data from the SFX resolver ebook and journal lists. Matching of the journal/ebook data with the platform information is on platformid.









