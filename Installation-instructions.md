You need sever /computer with WebServer (Apache) + PHP + PDO (php library) + PostgreSQL.

1. Download/clone all project files.
2. In zip file **DbDump2025-06-24.zip** You should upload PostgreSQL database dump into Your PostgreSQL database.

2. Edit file:
**setup/set#tings.php** You should specify Your info.

_$BaseHost='https://kolya.it-russia.org/PG2025/';_ //-- Your server name and folder where You put files of project

_$Default_Lang='RU';_ //-- Default language for application, currently system supports RU/EN/FR languages

_$db_host = "localhost";_ //-- PostgreSQL server (how PHP/Apache see it)

_$db_base = "kolya";_ //-- I create in PostgreSQL database with name **kolya**, You could change it
 

_$TmpFilesDir='/var/var/Files/Kolya';_ //-- Where is temp files will be located (Apache user should have permition to write there)

_$SecTxtMsg='-Your secret combination-';_ //-- 20-50 chars text combination for security purposes  

_$db_user="kolya";_ //-- I create in PostgreSQL user **kolya**, You could change it


_$db_pass="-- Pass to DB--";_ //-- Password for db_user to PostgreSQL database 

_//=====================================================_

_function GetBaseHost() {_
  
_return  'https://kolya.it-russia.org/PG2025/';_ //-- Should be same as $BaseHost

_}_
_//=====================================================_
