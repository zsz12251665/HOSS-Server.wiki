# Server Environment

HOSS-Server should be hosted on a [Linux](https://www.linux.org/) server with [Apache](http://www.apache.org/) using [PHP](https://www.php.net/) and [MySQL](https://www.mysql.com/) (accessed by `mysqli`). For example, our testbench is using the following configuration. 

| Component            | Requirement    | Testbench          | Remarks                                                                               |
| -------------------- | -------------- | ------------------ | ------------------------------------------------------------------------------------- |
| Operating System     | Linux or macOS | Ubuntu 18.04.4 LTS | We require that the upload path should ends with `/`, which Windows uses `\` instead. |
| Web Server           | Apache         | Apache2            | `.htaccess` is required to redirect 404 error page, which is an Apache standard.      |
| Language Environment | PHP 5+         | PHP 7.3            | The server scripts are written in PHP. So no second choice...                         |
| Database             | MySQL          | MySQL 5.7          | The system is designed to use MySQL database.                                         |

We also highly recommend you to install phpMyAdmin to manage your MySQL database. 

# Installation steps

1. Unpack the code package at your server or clone the repository to your server; 
2. Configure your Apache and get the MySQL Server ready; 
3. Access the system to use quick configuration; 
4. Add the students and homeworks in `admin.php`; 
5. The system is ready! 

# Attention

- The MySQL database should output in `UTF-8`. 
- Before the system get online, you should adjust your uploading limit to a proper value in `php.ini` based on your requirement and server plan. 
	- `file_uploads = on` (Enable file uploads)
	- `upload_max_filesize = 4G` (Set the maximum upload file size as 4GB)
	- `post_max_size = 4G` (Set the maximum post request size as 4GB)
	- `max_execution_time = 3600` (Set the maximum execution time of each PHP page as 3600 seconds)
	- `max_input_time = 3600` (Set the maximum data receiving time of each PHP page as 3600 seconds)
	- `memory_limit = 4G` (Set the maximum RAM available of each PHP page as 4GB)
- Make sure the directory authority is provided to the scripts to ensure the installation and the uploads. 
- Do **NOT** use Internet Explorer or any other browsers powered by Trident (the core of IE)! The browser script of the system is not compatible in these ones. And we will **NOT** fix [this bug](https://github.com/zsz12251665/HOSS-Server/issues/3)! 