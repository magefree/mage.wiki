![XMage logo](https://github.com/magefree/mage/blob/master/Mage.Client/src/main/resources/label-xmage.png)
# MAGE - Magic, Another Game Engine

XMage allows you to play Magic against one or more online players or computer opponents. It includes full rules enforcement for over **10,000** unique cards (nearly 20,000 counting all cards from different editions). Starting with Eventide, all regular sets have nearly all the cards implemented ([detailed overview](https://github.com/magefree/mage/wiki/Set-implementation-list)).

There are public servers where you can play XMage against other players. You can also host your own server to play against the AI and/or your friends.

You can visit the XMage forum [here](http://www.slightlymagic.net/forum/viewforum.php?f=70).

## Features
* Deck editor, with  importer/exporter (load and save from/to clipboard/file). 
* Currently supported deck formats:
  * Importer:
     * Plaintext:
       * XMage (.dck)
       * XMage with information (.dck_info)
       * MTG Arena (.mtga)
       * MTG Online (.dek)
       * Magarena, Apprentice (.dec)
       * Magic Workstation (MWS) (.mwDeck)
       * Official magic.wizards.com website and others (.txt)
       * draft logs! (.draft)
     * XML:
       * Cockatrice (.cod)
       * OCTGN 2/3 (.o8d)
  * Exporter:
      * Plain text:
       * XMage (.dck)
       * XMage with information (.dck_info)
       * MTG Arena (.mtga)
       * MTG Online (.dek)
* Simple computer AI opponent
* Two player duel or a multiplayer free-for-all game with up to 10 players
* Supports special formats like Commander (up to 10 players), Cube, Tiny Leaders, Super Standard, Historic Standard
* There are two tournament types supported (elimination or swiss type handling), which can be played with up to 16 players:
  * Booster (also Cube) draft tournaments (4-16)
  * Sealed (also from Cube) tournaments (2-16)


## Installation
Download and install the [latest XMage release](http://XMage.de).
You will need to have Version 7 or later of the [Java Runtime Environment](http://java.com/en/).

Look [here](http://www.slightlymagic.net/forum/viewtopic.php?f=70&t=13632) for more detailed instructions.
[Here](http://github.com/magefree/mage/wiki/Release-changes) you can find a log of the latest changes.

## Running local server
* Look [here](https://github.com/magefree/mage/issues/5597#issuecomment-465647095) for instructions to setup local server and play it with friends (computers with router/NAT);
* Look [here](https://www.reddit.com/r/XMage/comments/ebz4fd/guide_xmage_as_a_service_on_ubuntu/) for instructions to setup server as a service in linux base systems like Ubuntu.

## Running public server
* Look [here](https://github.com/magefree/mage/issues/5305#issuecomment-419691369) for instructions to run cloud server with docker (like DigitalOcean);
* Look [here](https://www.slightlymagic.net/forum/viewtopic.php?f=70&t=15898) for instructions to run own server;
* Look [here](https://github.com/magefree/mage/issues/5388#issuecomment-429671118) for instructions to run admin panel to manage server's users and tables;
* Look [here](https://github.com/magefree/mage/issues/586#issuecomment-57984707) for recommended settings on big servers (with 50+ online users).

## Developer

If you are interested in developing XMage, here are some useful resources:
* [Developer Getting Started](http://github.com/magefree/mage/wiki/Developer-Getting-Started)
* [Developer Notes](http://github.com/magefree/mage/wiki/Developer-Notes)
* [Developer Testing Tools](http://github.com/magefree/mage/wiki/Developer-Testing-Tools)
* [Developer HOWTO Guides](https://github.com/magefree/mage/wiki/Developer-HOWTO-Guides)
* [List of cards that will not implemented on xmage (but you can try)](https://github.com/magefree/mage/wiki/List-of-cards-that-will-not-be-implemented-on-Xmage) or [use github to find it](https://github.com/magefree/mage/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3A%22tracking+set%22+is%3Aopen+)
* [Double Faced Cards](http://github.com/magefree/mage/wiki/Double-Faced-Cards)
* [Parse spoilers web page to get card data in mtg-cards-data.txt file format](http://github.com/magefree/mage/wiki/Parse-mtgsalvation-spoiler-data)
* [Card Requests](http://www.slightlymagic.net/forum/viewtopic.php?f=70&t=4554)
* [Tournament Relevant Card Requests](http://www.slightlymagic.net/forum/viewtopic.php?f=70&t=14062)
* [Creating a new release](https://github.com/magefree/mage/wiki/Creating-a-new-release-for-xmage)

