# IDE
## Java
* Install the latest JAVA SE JDK 7 or JDK 8 package
* Link: [Java SE JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html).
* There are also Java SE Development Kit (JDK) Cobundles that include Java JDK and Netbeans that you can use.

# IDE
We recommend using NetBeans or IntelliJ for developing. You can still use Eclipse if you want to. 

## Netbeans
### Steps to retrieve, build and run XMage
1. Install [NetBeans](http://netbeans.org/). We recommend to install at least version 7.2 because it has git support by default. 
2. Start NetBeans and clone the code repository from there: _Team -> Git -> Clone_.
 * this is the URL for the repository: `https://github.com/magefree/mage.git/`
 * select the master branch
3. Now you can use _File -> Open Project_ and point to the location where you downloaded XMage to open the project. Open the "Mage Root" project and activate the checkbox "Open Required Projects". Now all the XMage projects should be opened and shown in the "Projects" view.
4. Build the complete project (with dependencies) by selecting the "Mage Root" project and choosing "Build with Dependencies" from the context menu. (At least on windows and linux systems it's neccessary to deactivate the "Compile On Save" option in the project Properties -> Build -> Compile panel for the "Mage Client", "Mage Server" and "Mage Tests" project to successfully build the project). 
And don't worry if the test project brings up some failures. That can always happen if we created some test cases for existing bugs and the bugs are not fixed yet. If all builds before the Test project you're already fine to run the server and the client.
* _If you use the Java 64-bit version you can get a "BUILD FAILURE" by compiling the "Mage Sets" project. Then the maven child process that compiles the project needs more memory to compile this project. You can raise the used memory for this task in the project properties. Open the Project properties of "Mage Sets" and select the "Actions". Select the action "Build project" and add the String "Env.MAVEN_OPTS=-Xms512m -Xmx512m" to the "Set Properties" field. You can also assign more memory to speed it more up. Try again to build the project._
(thanks to [Set MAVEN_OPTS within Netbeans](http://stackoverflow.com/questions/17348882/netbeans-7-3-how-to-set-maven-opts-e-g-maxpermsize)).
5. Run "Mage Server" project by selecting the project and selecting "Run" from the context menu (Main Class to select: "mage.server.Main"). 
Maybe you need to set some options for the virtual machine in the run section of the project properties to avoid **out of memory exceptions**.  
e.g. `-Xss16m -Xms512m -Xmx512m -XX:PermSize=64m -XX:MaxPermSize=256m -Xverify:none`    
Since Java 8 the MaxPermSize is no longer needed because the memory handling in Java 8 was changed.
6. Run "Mage Client" project by selecting the project and selecting "Run" from the context menu (Main Class to select: "mage.client.MageFrame"). Connect to the local XMage server you started and check if all works as intended.
It can be useful to set some VM Options in the Run tab of the project properties.   
`-Xverify:none -client -Xss2m -Xms512m -Xmx512m -XX:+PerfBypassFileSystemCheck`  
This speeds up the application start and assigns the available memory for the JVM.
7. That's it. Now you can start to improve XMage and send us your code additions.

### Notes
Even though Netbeans has native support for both maven and git, it is still useful to have them installed external to the IDE too.



## Where to go from here
Good starting point is to look for some simple cards that are not implemented yet and try to implement them (user always the perl script to generate the java body of the new card). Look for similar cards that are already implemented to know what you have to code in the card class. Best use our [card implemented tracking tool](http://ct-magefree.rhcloud.com/cards) to search and find such cards that are already implemented. If you finish the coding for cards you can do a pull request to commit the new cards or fixes to the XMage main repository. We will take a look at your commited code and merge it or give you some feedback, what should be changed.

Read about the used tool on this page (take notice of the gen-card.pl sript in the Perl section).  
Read the [Developer Notes](Developer-Notes).  
Read about how to [test](https://github.com/magefree/mage/wiki/Developer-Testing-Tools).  
Read about using [Code Templates](Code-Templates) that can help you to code cards.  

# Tools
## Maven

MAGE is a [Maven](http://maven.apache.org/) project so it is a good idea to have it. A guide on installing it can be found [here](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html).

To run a Maven task just open up a console/terminal and go to the root of XMage (you'll see a pom.xml file there) and then type `mvn` and add any of the following parameters:  
`clean` <- cleans the project  
`install` <- builds the project  
`-DskipTests` <- skips the tests

For example, you can use the following command:  
`mvn clean install -DskipTests`

## Git
This is the versioning tool we are using. You can get it from [here](http://git-scm.com/). If you are not familiar with it here is a quick rundown.

When cloning the repository you will have a branch located on your PC. The commits you make will be on your local branch. If you want to send your changes to the server you have the following commands:  
`fetch` <- it gets the latest changes, usually from the master branch (they aren't applied yet)  
`merge <branch>` <- it merges the changes you've got using fetch within your local branch  
`pull` <- it does a fetch immediately followed by a merge  
`rebase <branch>` <- it applies your commits on top of the specified branch  
`push` <- it pushes your commits to the server (master branch)

To avoid merge commits you can use rebase. You use this when someone pushed changes to the server and you didn't have them locally when you commited. The GUI doesn't offer this feature so you will have to use the git bash. Here are the commands you will have to execute one after the other to do it:  
`git fetch origin`  
`git rebase origin/master`

The first command fetches the latest changes from origin. The second command rewinds your changes, applies the fetched changes and then recommits your changes on top of the new branch head. If there were merges that couldn't be automatically resolved you will still need to do them but the case where this is necessary is rare while working on XMage.

## Perl

In the Utils directory from the projects root directory you will find a couple of Perl scripts. You'll need to have Perl installed to be able to use them. Also install the Text-Template package for it (using the package manager or copy it manually to ..\Perl\lib\Text\ and rename it to Template.pm). Please make sure to read the readme.txt. This file isn't large but contains very usefull information. ([template.pm](http://perl.plover.com/Template/Template.txt))

The script you should definetly be using from here is **gen-card.pl**. This is used to generate the basic java file for a card. It's a lot easier to create new cards with this script. Open a CMD/DOS window in your /[your_project_dir]/utils/ directory and start "gen-card.pl". You will be prompted to enter a card name. If you do, the scripts creates the basic java file for this card (it also creates all the needed files, if the cards does exist multiple times in different sets). After that you "only" have to implement the abilities of the card.
Don't forget to create a file named author.txt in which you write your username. This will be used for @author in the generated file.
## H2 Database
XMage uses a H2 database in the client, server and test project, that includes card and extension/set data to provide a faster access to the needed card data.
If don't you see a newly implemented card after building the needed projects it's probably because the card is not added to the client H2 db. The deck editor works with the H2 client db to show the included cards.
After adding new cards in the IDE you have to check the "force database update" check box in the connect dialog window of the client to get the client db updated. Alternatively you can delete all files in the db folder of the client before connecting leading also to a db copy of the server db.
As the xmage server program is started, all missing card entries for the card db are generated from the card classes. For all already existing card records nothing happens this way.
That means if you change the implementation of a card that has influence of the db record, you have to delete the db files of the server before starting the xmage server, so the changes to the card class will be reflected to the db file of the server.

## JBoss
The client server communication of XMage is done by JBoss Remoting 2.
[Documentation](http://www.jboss.org/jbossremoting/documentation/v2.html)