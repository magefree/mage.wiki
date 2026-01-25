# Introduction
Before proceeding, please read [Project Overview](https://github.com/magefree/mage/wiki/Project-Overview), [Setting up your Development Environment](https://github.com/magefree/mage/wiki/Setting-up-your-Development-Environment) and [Development Testing Tools](https://github.com/magefree/mage/wiki/Development-Testing-Tools).

Repo has many features requests and active bugs, some of it are easy to research and fix. So you can look for [good first issue tags](https://github.com/magefree/mage/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22good%20first%20issue%22).

Below you can found howto guides or developer's checklist. XMage have some usefull perl scripts in game's folder to generate code, build or process other dev tasks. But all actions can be done manually without perl installation.

Content:
* [Adding a new card](#add-new-card)
* [Adding a new token](#add-new-tokens)
* [Adding token support in new set](#add-tokens-support-in-new-set)
* [Adding a new set](#add-new-set)

# Add new card
 1. Select card to implement (example: "Anvilwrought Raptor");
 2. Find out all info about card on Scryfall. [Anvilwrought Raptor](https://scryfall.com/card/ths/211);
 3. Make sure it's not implemented yet -- search source code for `Anvilwrought Raptor` or the file `AnvilwroughtRaptor.java` (remove spaces)
 4. Find old card with the same/similar abilities using [Scryfall's advanced oracle search](https://scryfall.com/search?as=&order=&q=%28o%3AFlying%2C+o%3Afirst+o%3Astrike%29)
 5. Prepare empty card stub:
    * By use of the `gen-card.pl` perl script explained in [Setting up your development evironment](https://github.com/magefree/mage/wiki/Setting-up-your-Development-Environment#perl-1);
    * By creating a new `.java` class file and copying the source code from a similiar card:
      * Rename java class to card name in [Camel Case Notation](https://en.wikipedia.org/wiki/Camel_case) without any special chars or spaces (example: `Angrath, the Flame-Chained` -> `AngrathTheFlameChained`);
      * Check out card type, cost and subtype of new card;
      * Remove useless abilities/code from the old card;
6. Add card's abilities:
    * Copy paste code from a similar card;
    * Change and setup that code to your cards, e.g. change filter or condition;
    * Use IDE code completion to hint the correct class and method access
      * They all have same names as they would be on a card. E.g. Flying: `this.addAbility(FlyingAbility.getInstance());`
7. Add new card to set's list:
    * [ ! ] If you used the perl script in step 5. it will already have done this, so skip to step 8.
    * Find set's file in `..\Mage.Sets\src\mage\sets\YOUR_SET_NAME.java`;
    * Copy paste line from any other card near and change it to your card;
    * Check out `card name`, `card number`, `card rarity` and `card class name`;
    * If your card has different images then add new line for each image but with different card numbers like "123a", "123b", "123c";
8. All done, now time to test:
    * Restart test server and client from your source in `test mode`. (See [Server test mode](https://github.com/magefree/mage/wiki/Development-Testing-Tools#testing-strategies));
    * If XMage can't find your card name (see errors log or check it in deck editor)
      * You can try to delete all `cards*.db` files in developer folder -- it forces XMage to recreate a new database.
      * Alternatively try checking the box "Force update of card database" in the client application on its startup screen;
    * Make sure your card works fine and has the same text as it has on paper (hint: if card's have wrong or missing text then the ability settings was incorrect -- try to fix it first);
    * Warning: xmage doesn't update card text after changes, so you need to clean up `\Mage.Client\db\` folder to generate cards database or run single unit test `test_showCardInfo` to check rules text in real time by command:
      * `mvn install test -DfailIfNoTests=false -Dtest=VerifyCardDataTest#test_showCardInfo`
    * Run all xmage tests, they all must be green (see [xmage testing tools](https://github.com/magefree/mage/wiki/Development-Testing-Tools));
    * Try to download card image (use xmage download images window for card's set);
8. Commit changes (card & set file) and open a pull request on github
    * Using git is mentioned in [Development Workflow](https://github.com/magefree/mage/wiki/Development-Workflow#project-preparation-and-pull-request-creation)

# Add New Tokens

## How XMage tokens work

All tokens are stored in a list at [`tokens-database.txt`](https://github.com/magefree/mage/blob/master/Mage/src/main/resources/tokens-database.txt). This is the "database" for tokens, and it is manually edited. 

The specification for adding an entry is [documented in the database itself](https://github.com/magefree/mage/blob/15cd693acb8901306a09effbd9a0334ef123f36c/Mage/src/main/resources/tokens-database.txt#L19-L26)

For each set, entries are inserted to associate the correct token classes to it. This enables the same token to have set-specific images.

Adding a new set takes the convention of:

```
# SETCODE
|Type:Set|Token Name|Image Number|Token Class Name|
|Type:Set|Token Name|Image Number|Token Class Name|
|Type:Set|Token Name|Image Number|Token Class Name|
```

As an example:

```
# EOE
|TOK:EOE|Drone||DroneToken2|
|TOK:EOE|Human Soldier||HumanSoldierToken|
|TOK:EOE|Lander|1|LanderToken|
|TOK:EOE|Lander|2|LanderToken|
|TOK:EOE|Lander|3|LanderToken|
|TOK:EOE|Lander|4|LanderToken|
|TOK:EOE|Lander|5|LanderToken|
|TOK:EOE|Munitions||MunitionsToken|
|TOK:EOE|Robot||RobotToken|
|TOK:EOE|Sliver||SliverToken|
```

For tokens that have been used across multiple sets, you can just re-reference the existing Token Class Name.

Some sets feature the same token multiple times with different art work. To distinguish these, declare an image number, starting with 1 for the first, and incrementing for each iteration. This is specifically for tokens that are mechanically identical with the same name, in the same set.

While not enforced, it is encouraged to list tokens alphabetically by name, per set, to make human-parsing easier.

To configure XMage to be able to fetch the correct artwork, a corresponding entry then needs to be added to [`ScryfallImageSupportTokens.java`](https://github.com/magefree/mage/blob/master/Mage.Client/src/main/java/org/mage/plugins/card/dl/sources/ScryfallImageSupportTokens.java) by following the established convention there. 

## How to add new tokens and downloads:

  * Open the set's [Scryfall token list](https://scryfall.com/sets?type=token);  
![shot_200607_061727](https://user-images.githubusercontent.com/8344157/83958766-9d845180-a886-11ea-9639-26b828f90ea0.png)
  * Take first token name and search on scryfall with `oracle:token set:m19 oracle:<token_name>` -- you can find all cards that uses that token;  
![shot_200430_140544](https://user-images.githubusercontent.com/8344157/80698546-b3fef680-8aeb-11ea-827c-6902b4d24d40.png)
  * Search that cards source code in xmage and look at token creating code. It can use different token classes.  
![shot_200430_140436](https://user-images.githubusercontent.com/8344157/80698457-8fa31a00-8aeb-11ea-947f-524306ca801a.png)
  * Add each token usage in `tokens-database.txt`. Tokens with same name but different images and classes must have different indexes (1,2,3) and classes:  
<img width="270" height="239" alt="Screenshot 2026-01-25 at 4 10 26 PM" src="https://github.com/user-attachments/assets/2f789683-559f-4eaa-a48c-fd530efc30e6" />

  * Open `ScryfallImageSupportTokens.java` and add direct link to download image for same token's index;
![shot_200430_140206](https://user-images.githubusercontent.com/8344157/80698208-30450a00-8aeb-11ea-8bc7-6e76f5888f0d.png)
 * Same for emblems, but it must use specific name notations in tokens and scryfall files.

# Add new set
1. Create the new set's java file in the `..\Mage.Sets\src\mage\sets\` folder, by copy-pasting a template from any other set (e.g. `ExplorersOfIxalan.java`);
2. Setup official set code and release date (use [scryfall for set's info](https://scryfall.com/sets));
3. Add new cards to set ([see above](#add-new-card));
4. Add new tokens to set ([see above](#add-new-token));
6. Setup **set symbols download** options:
    1. Go to `..\Mage.Client\src\main\java\org\mage\plugins\card\dl\sources\GathererSets.java`;
    2. Add set's code to one of the supported list (most likely: `symbolsBasic`);
    3. Add replace code when source uses non standard codes (example: `codeReplacements.put("CMA", "CM1");`);
6. Setup **card images download** options:
    1. Find current supporting images sources `DownloadSources` in `..\Mage.Client\src\main\java\org\mage\plugins\card\images\DownloadPicturesService.java` file;
    2. For each image source that you can download go to class file (example: `ScryfallImageSource.java`);
        1. Add set's code to supported (example for scryfall: `supportedSets.add("OGW");`);
        2. Add replace code when source uses non standard codes (example for scryfall: `put("DD3GVL", "gvl");`);
    3. If set's can be downloaded then remove that code from global ignore list (`ignore.urls` in `C:\mage\Mage.Client\src\main\resources\image.url.properties` file);
7. Setup **token images download** options:
    1. Some sources can support tokens download: if so then repeat cards images setup but search source code for tokens data (start with `getTokenImages()` method from java class, example: `..\Mage.Client\src\main\java\org\mage\plugins\card\dl\sources\TokensMtgImageSource.java`);
    2. Add tokens data to `..\Mage.Client\src\main\resources\card-pictures-tok.txt`;
    3. Find each new token class and add set's code to supported list `tokenImageSets.addAll` (example: `..\Mage\src\main\java\mage\game\permanent\token\SaprolingToken.java` -- it's will help xmage to select token image on battlefield by set's priority (see `image.url.properties` file);

