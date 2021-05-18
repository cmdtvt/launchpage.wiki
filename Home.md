# Welcome to Launchpage wiki!

Launchpage is a starting page for your web browser inspired by Opera internet browser's speed dial. Idea for the launchpage is that it will work on multiple devices and it isn't as browser dependant as Opera's speed dial.
Launchpage let's you store links to different webpage's when you start your browser.


# Installation

To install launchpage follow the next steps.

 1. Place launchpage's files into a folder that is acceccable from the internet.
 2. Create database account and install the included database_empty.sql file.
 3. From launchpage's files modify settings.php to connect launchpage to your database. ($db_name, $db_user, $db_password)
 4. When navigating to the launchpage's website if no error's are shown page is ready for use.

# Accounts
Launchpage comes with premade system account. If user is visiting the site and is not logged in all added links from system account are shown. Because of this system account is marked as dissabled so it is not possible to log into it for safety reasons.


## Using different database driver.
In some cases you migth wanna sue different database driver for the page. In these cases  you can modify db.php file from launchpage's includes folder. All database actions are done by this file so as long as output is the same things should work fine.