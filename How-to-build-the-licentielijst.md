1) Download all files from the 'licentielijstmap' to a local directory and give it the same name.

2) Acquire the Datatables plugin for jQuery together with the Editor-extension from: https://datatables.net/

3) Unpack the datables plugin to a folder DataTables inside the folder 'licentielijstmap'.

4) Unpack the Editor extension to a folder called Editor in the 'licentielijstmap'.

5) Execute the readersonline.sql script your MySQL server. This will create a database called "readersonline". This database contains the tables ebookslijst, tijdschriftenlijst, uitgeverplatform with some sample data for a number of ebooks, journals and collectionplatforms.  Alsso there are two tables which are used for the login script: members and login_attemps. The file memebers contains the credentials of a test_user.

6) Fill in the username and password for your MYSQL database in: licentielijstmap/Editor/lib/config.php

To secure the Edit-part of the website the loginscript on the followinng webiste is used:
https://www.wikihow.com/Create-a-Secure-Login-Script-in-PHP-and-MySQL

7) For the login script the database username and password must be filled in in the following script: licentielijstmap/licentielijsten/include/psl-config.php

8) After that you can login to the secured part with the follwong username/password combination:
Username: test_gebruiker
Email: test@bibliotheek.nl
Password: Wachtwoord01

Please add a new user and delete this account after first use!




