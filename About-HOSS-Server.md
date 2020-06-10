# About HOSS-Server

The `HOSS-Server` repository is the server script for HOSS (Homework Online Submit System) developed by [@zsz12251665](https://github.com/zsz12251665) and [@whaohan](https://github.com/whaohan) from SCUT. Users can access the service directly through the webpages within the server scripts. 

# Origin

During the COVID-19 outbreak, all the lectures were given online, so was the homework. As it is much harder to collect and count the e-homework from instant message applications like QQ and WeChat than hard copies (some of them even required renaming), we decided to set up a server for classmates to submit their homework so that the counting and renaming can be automatically completed. With HOSS-Server, the student in charge of this can save his/her time to focus on study rather than homework. 

# Files

- `admin.php`: Administrator management page
- `download.php`: Downloading operation submit page
- `homework.php`: API for the homework list (formatted in JSON)
- `index.php`: Homework submitting page
- `install.php`: Fast install & configure page (only when install for the first time)
- `local.php`: Server parameters configuration page (automatically created while installing)
- `modify.php`: Modifying operation submit page
- `sql.php`: MySQL interfaces repackaging functions
- `upload.php`: Uploading operation submit page
- `verify.php`: Verify the submission for specified homework of specified student submit page (API only)
- `404.html`: HTTP 404 Error Page
- `README.md`, `LICENCE`: Documents & Licence
- `.htaccess`, `.gitignore`: Apache & Git configuration files (Please ignore it)
- `css/`, `img/`, `js/`: CSS stylesheets, Image resources & JavaScript browser scripts
- `favicon.ico`: The website icon (please replace it with your own)

# Cautions

- HOSS **does NOT support IE-based browsers (using Trident as the core)**, as well as the "Compatibility Mode" of some browsers. 