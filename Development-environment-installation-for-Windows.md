# Development environment installation for Windows
* Download and install [EasyPHP 14.1](https://www.easyphp.org/save-easyphp-devservervc11-latest.php).
* Clone [mafiaratings.git](https://github.com/szotin/mafiaratings) to C:\Program Files (x86)\EasyPHP-DevServer-14.1VC9\data\localweb\projects. Cloning should create mafiaratings directory inside projects.
* Make sure mysql.exe (C:\Program Files (x86)\EasyPHP-DevServer-14.1VC9\binaries\mysql\bin\mysql.exe) is in the search path.
* Download and extract file [mafia_data.zip](https://mafiaratings.com/downloads/mafia_data.zip). You have to contact me (szotin@gmail.com) to get access to this file.
* This file contains directories pics and sounds. It also contains sql script mafiawor_mafia.sql.
* Copy directories pics and sounds to C:\Program Files (x86)\EasyPHP-DevServer-14.1VC9\data\localweb\projects\mafiaratings.
* Open local administration tools web site http://127.0.0.1/home/
* Go to MySQL Administration. Create database mafia.
* Open command line. Go to the directory where your downloaded file mafiawor_mafia.sql is located.
* Run: 
mysql -u root mafia < mafiawor_mafia.sql
* It should create all the database tables and fill them with data.
* Go to directory C:\Program Files (x86)\EasyPHP-DevServer-14.1VC9\data\localweb\projects\mafiaratings\js\src.
* Run compile-debug.bat.
* Go to directory C:\Program Files (x86)\EasyPHP-DevServer-14.1VC9\data\localweb\projects\mafiaratings\include.
* Create file google_geo_key.php with the next content:
`<?php
define('GOOGLE_API_KEY', '');
?>
`
* Open: http://127.0.0.1/projects/mafiaratings
* Source files are in C:\Program Files (x86)\EasyPHP-DevServer-14.1VC9\data\localweb\projects\mafiaratings