# Development environment installation for Windows
* Download and install [EasyPHP 17](https://www.easyphp.org/save-easyphp-devserver-latest.php).
* Clone [mafiaratings.git](https://github.com/szotin/mafiaratings) to C:\Program Files (x86)\EasyPHP-Devserver-17\eds-www. Cloning should create mafiaratings directory inside it.
* Make sure mysql.exe (C:\Program Files (x86)\EasyPHP-Devserver-17\eds-binaries\dbserver\mysql5717x86x260722180534\bin\mysql.exe) is in the search path. The path might be different, but it gives you the idea where to find it.
* Run EasyPHP and make sure the dashboard is accessible. In the dashboard run HTTP and DB servers. Make sure 127.0.0.1 is accessible. Note that most likely you need to run EasyPHP as administrator.
* Run create_sample_db.bat in the mafiaratings root directory.
* Check that the MySQL database mafia with all tables is created. 
* Go to the directory mafiaratings\js\src.
* Run compile-debug.bat.
* The site should be working at URL: http:/127.0.0.1/mafiaratings with sample data.
* All users can login with password 1. User Admin has all possible permissions. Admin password is the same: 1.