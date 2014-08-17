# Testing Mage
## Test Mode
Mage has a test mode, that helps you with testing implemented cards or other changes. Therefore you have to start the mage server in the test mode. The test mode will be active if you set the `-testMode` option to `true`.  
For doing this in Netbeans you select the MageServer project and use: Set Configuration -> Customize... -> Categories: -> Run -> Arguments: _ and insert `-testMode=true`.

This option gives you on the games panel an additional button "Quick Start". With this button you can immediately start a game that uses decks that have to be stored with the name `test.dck` in the Mage Client project directory.

Also you have an additional button (smiley) inside the small player status box to the left. If you push this button during the match, mage adds cards to the hand, library or battlefield, that are defined in the file `init.txt` that has to be located in the `Mage.Server/config` directory. There already exists an init.txt.example file, that explains the needed format of the file. During a test game you can change the `init.txt` file, push the smiley button in MAGE and get the cards you need in the zone you want to test your changes in.

Here is a sample `init.txt`:

    battlefield:Human:Forest:3
    library:Computer:Plains:1
    graveyard:Computer:Plains:1
    hand:Human:Lightning Bolt:1

To be able to use this test mode you also need 2 more deck files in the `Mage.Client` directory.
* `test.dck` - a deck that will be loaded for both players (Human and Computer)
* `cheat.dck` - can be empty

## The "Mage Tests" project 
Within the Mage Tests projects can be created automatic tests, that run if you build the project.
So if you made changes to the MAGE core, it is recommended to run these tests to see, if your changes have broken any other logic that is checked with the test cases implemented in the Mage Tests project.
It's also recommended to create a new test for errors that are not yet covered by the existing tests. If you've created a new test that points out an error, to run this test is an easy way to check, if the error is fixed by a change you made to fix it. This test does also help other developers to get aware, if changes they made lead again to this kind of error.