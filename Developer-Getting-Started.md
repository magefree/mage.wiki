# IDE
# IDE
We recommend using NetBeans or IntelliJ for developing. You can still use Eclipse if you want to. 

## Netbeans
### Steps
1. Install [NetBeans](http://netbeans.org/). We recommend to install at least version 7.2 because it has git support by default. 
2. Start NetBeans and clone the code repository from there: _Team -> Git -> Clone_.
 * this is the URL for the repository: `git@github.com:magefree/mage.git`
 * select the master branch
3. Now you can use _File -> Open Project_ and point to the location where you downloaded mage to open the project.

### Notes
Even though Netbeans has native support for both maven and git, it is still useful to have them installed external to the IDE too.

### Code templates in Netbeans
It's handy to use code templates for code constructs you need often. The code templates can be defined here: _Tools -> Options -> Editor -> Code Templates (Language=Java)_.
You define an "Abbreviation" the "Expand Text" and optional a description.
As you enter the abbreviation followed by a tab in the code, the netbeans editor changes the abbreviation to the expand text.  
**Examples:**  
Abbreviation:  
`Psf`  
Expand Text:  

    ${no-format}public static final
Abbreviation:  
`ose` - OneShotEffect  
Expand Text:  

    class ${effectName newVarName default="New"}Effect extends ${osef type="mage.abilities.effects.OneShotEffect" default="OneShotEffect" editable="false"}<${effectName}Effect> {

        public ${effectName}Effect() {
            super(Outcome.Benefit);
            this.staticText = "${selection}${cursor}";
        }

        public ${effectName}Effect(final ${effectName}Effect effect) {
            super(effect);
        }

        @Override
        public ${effectName}Effect copy() {
            return new ${effectName}Effect(this);
        }

        @Override
        public boolean apply(${game type="mage.game.Game" default="Game" editable="false"} game, ${ability type="mage.abilities.Ability" default="Ability" editable="false"} source) {
            return false;
        }
    }

# Tools
## Maven

MAGE is a [Maven](http://maven.apache.org/) project so it is a good idea to have it. A guide on installing it can be found [here](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html).

To run a Maven task just open up a console/terminal and go to the root of MAGE (you'll see a pom.xml file there) and then type `mvn` and add any of the following parameters:  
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
`pull` <- it does a fetch immediately followed by e merge  
`rebase <branch>` <- it applies your commits on top of the specified branch  
`push` <- it pushes your commits to the server (master branch)

To avoid merge commits you can use rebase. You use this when someone pushed changes to the server and you didn't have them locally when you commited. The GUI doesn't offer this feature so you will have to use the git bash. Here are the commands you will have to execute one after the other to do it:  
`git fetch origin`  
`git rebase origin/master`

The first command fetches the latest changes from origin. The second command rewinds your changes, applies the fetched changes and then recommits your changes on top of the new branch head. If there were merges that couldn't be automatically resolved you will still need to do them but the case where this is necessary is rare while working on MAGE.

## Perl

In the Utils directory from the projects root directory you will find a couple of Perl scripts. You'll need to have Perl installed to be able to use them. Also install the Text-Template package for it (using the package manager). Please make sure to read the readme.txt. This file isn't large but contains very usefull information.

The script you should definetly be using from here is **gen-card.pl**. This is used to generate the java fle for a card. Don't forget to create a file named author.txt in which you write your username. This will be used for @author in the generated file.