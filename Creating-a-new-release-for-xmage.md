This documents describes the steps that has a developer to to, to release a new public version of XMage.
It distinguishes technically between a minor and a major release change. Minor release changes can be used if no changes are done concerning the interfaces of the client and server part of xmage. A major release prevents the usage of older clients with another major release number, so problems with that are prevented. Otherwise there are no fixed rules when and why to do minor or major releases.

# Development steps

This part describes what to to on the development side, to create a new release.

## 1. Updating the version number
Change the version information in [MageVersion.java](https://github.com/magefree/mage/blob/master/Mage.Common/src/main/java/mage/utils/MageVersion.java).
Normally MAGE_VERSION_PATCH for a major and MAGE_VERSION_MINOR_PATCH for a minor patch.

## 2. Update the DB version if neccessary

### CARD_CONTENT_VERSION
The file [CardRepository.java](https://github.com/magefree/mage/blob/master/Mage/src/main/java/mage/cards/repository/CardRepository.java) includes the CARD_CONTENT_VERSION number, that should be increased by 1, if the released version has a changed set of cards (nomally cards were added). So if the client connects to the new server version, he can request the updated card DB content and the client card editor is showing all available cards.

### CARD_DB_VERSION 
The file [CardRepository.java](https://github.com/magefree/mage/blob/master/Mage/src/main/java/mage/cards/repository/CardRepository.java) includes also a CARD_DB_VERSION number, that needs to be increased, if the db structure of the cards DB was changed. That only happens rarely.

## 3. Update the version number in the project files (pom.xml) of all XMage projects

ONLY NEEDED FOR MAJOR RELEASE 

For this change one can use the pearl script [version-bump](https://github.com/magefree/mage/blob/master/Utils/version-bump.pl). If executed it shows the current version number (e.g. "1.4.32") and you are requested to enter the new major version number (e.g. "1.4.33"). The script than automatically updated all the pom.xml files of all projects with the new number.

## 4. Build an package
First take care, that the client card.db file is created/updated with the current release. The current version will be used in the created zip release file for the client and should be therefore up-to-date.
Use the pearl script [build-and-package]( https://github.com/magefree/mage/blob/master/Utils/build-and-package.pl) to create a new release zip file. If the script was executed without errors, the new release zip file is created to your local drive.

## 5. Create a release tag for github

Create a new release tag with the new release number with a name in the form "xmage_1.4.32V0". The "1.4.32" means the major release number and the "0" behind the "V" indicates the minor release number. This tag is late needed to upload the new release file to github and allow users to download the new release from github.

## 6. Update the Release notes

Go to the [Release-changes](https://github.com/magefree/mage/wiki/Release-changes) wiki page and create the section/page for the new release. Copy the gathered changes from the [Features-and-fixes-not-released-yet](https://github.com/magefree/mage/wiki/Features-and-fixes-not-released-yet) page to the section for the new release. After that reset the Features-and-fixes-not-released-yet page to a initial state.

## 7. Create the release within github

Go to the previously newly created tag for the release and edit the tag. Add a release title and a link to the release wiki page in the description. Uplaod the release zip file (that needs a little while) and publish the release if the upload is finished.

# Distributing steps

This part describes what to to on the distibution to a XMage server side, to create a new release.
The steps are based on the current xmage.de server installation and can vary, if you want to distribute the new version to another server.

## 1. Transfer the new version to the server

## 2. Update the \etc\init.d\mage-server-common

ONLY NEEDED FOR MAJOR RELEASE

## 3. Update the 