# Welcome to Launchpage wiki!

Launchpage is a starting page for your web browser inspired by Opera internet browser's speed dial. Idea for the launchpage is that it will work on multiple devices and it isn't as browser dependant as Opera's speed dial.
Launchpage let's you store links to different webpage's when you start your browser.

<img src="https://raw.githubusercontent.com/cmdtvt/launchpage/main/github_images/mainview.png" width="500" height="350">
<img src="https://raw.githubusercontent.com/cmdtvt/launchpage/main/github_images/login.png" width="500" height="350">
<img src="https://raw.githubusercontent.com/cmdtvt/launchpage/main/github_images/register.png" width="500" height="350">



# Installation

To install launchpage follow the next steps.

 1. Place launchpage's files into a folder that is acceccable from the internet.
 2. Create database account and install the included database_empty.sql file.
 3. From launchpage's files modify settings.php to connect launchpage to your database. ($db_name, $db_user, $db_password)
 4. When navigating to the launchpage's website if no error's are shown page is ready for use.

# Accounts
Launchpage comes with premade system account. If user is visiting the site and is not logged in all added links from system account are shown. Because of this system account is marked as dissabled so it is not possible to log into it for safety reasons.

NEVER DELETE SYSTEM ACCOUNT! SYSTEM ACCOUNT IS ACCOUNT WITH ID 0 !

# Settings
Settings can be easily stored and changed in settings.php file. If you wish to see more debug information about the program switch debug mode on from the settings. This makes the page print out extra information regarding different things on the site.

Settings has a setting called cookieLogin. If this is set to true user will be automatically logged back in to the site even if browser was closed.


# Database
In some cases you migth wanna use different database driver for the page. In these cases  you can modify db.php file from includes folder. All database actions are done by this file so as long as output is the same using different database driver should not be a problem. Current implementation uses MYsqli.

<img src="https://github.com/cmdtvt/launchpage/blob/main/github_images/database.jpg?raw=true" width="500" height="250">


