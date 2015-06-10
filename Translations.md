## Prerequisites
* You need to have Qt 5.5 installed. If you haven't, download and install it from http://www.qt.io/download-open-source/
* Follow the installation steps explained here: https://github.com/tim-sueberkrueb/material-browser/#installation

## Add support for a new language
* Use the tool lupdate to add new translation files (*.ts)
  *  Example: `$ /home/user/Qt5.5.0/5.5/gcc_64/bin/lupdate material-browser.pro -ts translations/de_DE.ts`

## Translate
* Use the Qt Linguist tool to open the translation files, make your changes and save the file

## Create binaries
* The tool lrelease is used to create the translation binary files that will be shipped with the application: 
  * Example: `$ /home/user/Qt5.5.0/5.5/gcc_64/bin/lrelease translations/*`

## More information
More information about Qt's internationalization system can be found here: http://doc.qt.io/qt-5/internationalization.html