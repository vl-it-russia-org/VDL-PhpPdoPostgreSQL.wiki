You need sever /computer with WebServer (Apache) + PHP + PDO (php library) + PostgreSQL.

1. Download/clone all project files.
2. In zip file **DbDump2025-06-24.zip** You should upload PostgreSQL database dump into Your PostgreSQL database.

2. Edit file:
**setup/set#tings.php** You should specify Your info.

_$BaseHost='https://kolya.it-russia.org/PG2025/';_

_$Default_Lang='RU';_

_$db_host = "localhost";_

_$db_base = "kolya";_

_$TmpFilesDir='/var/var/Files/Kolya';_


_$SecTxtMsg='-Your secret combination-';_

_$db_user="kolya";_

_$db_pass="-- Pass to DB--";_

_//=====================================================_

_function GetBaseHost() {_
  
_return  'https://kolya.it-russia.org/PG2025/';_

_}_
_//=====================================================_
