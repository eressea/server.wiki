# Public Changelog (work in progress!)

This is a log of changes that are relevant to users. Only the most important changes are listed. There is a [[German version|Liste der Änderungen]].

## Version 3.4 (effective DD-MM-YYYY, turn AAA/BBB/CCC for E2/E3/Deveron)

### Most important changes

- German orders should use the imperative form, that is ARBEITE, BEFÖRDERE, VERGISS. Some orders (still) have no imperative form: ALLIANZ, BANNER, BOTSCHAFT, DEFAULT, EMAIL, GRUPPE, KAMPFZAUBER, NACH, NUMMER, OPTION, PASSWORT, PIRATERIE, PRÄFIX, ROUTE, URSPRUNG. The old version (ARBEITEN, BEFÖRDERUNG, VERGESSE) still works, but this might change in future versions.
- PROMOTE has been shifted to another position in the sequence of orders. It is now just after RECRUIT, but before PAY NOT and before paying building maintenance.
- Region owners (in E3 and Deveron, not E2) now pay maintenance for lighthouses, markets, and harbours if those buildings are empty. In this case, they also get the benefits of those buildings. The region owner unit can turn this off with `PAY NOT <id>` for a specific building or `PAY NOT` (without parameter) for all buildings in the region he controls at once.
- DESTROY is now a long order.
- The English COMBAT order is now recognized correctly (and is different from COMBATSPELL and HELP COMBAT). FIGHT is recognized as an alternative for COMBAT, but it might not be supported in future versions.
- RESERVE now only takes stuff from other units if that stuff is not reserved by this unit. In the past this was based on the order of the units in the region.

### Further changes and fixes

- messages for the duration of magic paths have been corrected
- Monsters don't have cryptic names any more.
- Enemies revived by post combat spells keep their gear. (https://bugs.eressea.de/view.php?id=1962)
- Volcano outbreaks are reported correctly in neighboring regions.
- There will be a region message for empty buildings.
- The unit limit will now be report in the NR and CR. (https://bugs.eressea.de/view.php?id=2055)
- many, many minor bug fixes, code improvements, and tests


### Complete list of commits

> git log  upstream/version-3-4 ^upstream/version-3-3

**DONE:**

     7682d7f Merge pull request #105 from eressea/revert-103-cursefix
     2907560 Revert "fix messages for magic streets and good/bad dreams"
     e75ff86 Merge pull request #103 from stm2/cursefix
     05d4c80 corrected good dreams message
     1946db1 magic path warning was wrong way round
     b7e42ab Merge branch 'version-3-3' into version-3-4
     9bfae26 fix s/runtests on gelbbaer
     8a032eb Merge branch 'version-3-4' of github.com:eressea/server into version-3-4
     b17900e Merge pull request #100 from badgerman/version-3-4
     29fc0fe preview build script checks for a branch to build from (in build/.preview) fix int to bool conversions
     9218ecf build previews from the 3.4 branch
     d3524b9 do not write reports from tests
     04bbec2 turns out that set_param with null should remove the setting.
     eb5c912 Merge pull request #96 from badgerman/bug-1882
     3db403d functional test for GROW/BREED horses (Bug 1886)
     90dd700 BREED/PLANT/GROW are technically the same command, merge them. The new parser makes this easy.
     0aa002a Functional test for bug 1882: Verify that COMBAT/FIGHT/KÄMPFE have the desired effect.
     eed26ed Merge pull request #95 from badgerman/master
     14b1a16 when tests are modifying important global state, they should reset it in teardown. TODO: actually, they probably should not modify state in the first place.
    be6d2c5 Merge pull request #94 from badgerman/master
     4ed469c do not try setting luxury demand on oceans. add some old E3 tests, disable those that have rotted.
     66ba288 type in spell description (bug 2061). https://bugs.eressea.de/view.php?id=2061
     64ac0ae Merge pull request #93 from badgerman/master
     b713f65 Merge branch 'master' of github.com:badgerman/eressea
     b29a99f memory leak in special_directions.
     f1c6d35 unused variable, gcc complains
     9453aff fix running game-specific tests for E3, add them to the test suite.
     db08338 avoid fix_demand hitting an endless loop, kill bad use of static variables.
     5e10bc4 wait, no. tests did not pass when that change was made (for good reason, I assume).
     f524f23 superfluous semicolons and other small stuff. missing strings are an error, not a warning.
     e8ad542 more thorough cleanup of tokens.
     3b5653b all good tests cleanup after themselves.
     6abe180 free spellbooks correctly.
     e9c3a00 it sucks that get_translations sometimes returns tokens, and sometimes critbit_trees. How is anyone supposed to free that correctly?
     2fbb041 at_deprecated was causing a small memory leak.
     c39be8d more casual leak removal.
     80be0a8 I broke the Lua tests, must initialize resources in eressea.free_game binding
     e04a541 do not initialize resources in test_cleanup, that makes no sense.
     0566dca Merge branch 'master' of github.com:badgerman/eressea
     2289832 properly free items at cleanup.
     9f09b9b fixed memory leaks in tests, thanks to valgrind
     a55cb13 make valgrind happy when running tests (cleanup)
     49a77cd plug some more memory leaks.
     89ce04a this obviously cannot be const, then. fix the build.
     077a0ae plug some new memory leaks
     95ab282 avoid running over the array of locales in order.c when re-creating locales for tests.
     43351e0 parsing needs to return a static buffer if it has no argument
     6ffec70 Merge branch 'master' of github.com:eressea/server
     f8fd0be Merge pull request #92 from badgerman/master
     335f37a clarify some parsing code that valgrind complains about.
     880b965 Merge branch 'version-3-3'
     975b930 Merge branch 'version-3-3'
     f1008fa fix floating point exception.
     108a909 kill gc_add and gc_done, they were terrible ideas.
     4e94a95 remove dead code, move weight(unit) to unit.c
     901c70e config cleanup contd. createunit => create_unit, everywhere. make_undead_unit in zombies.c
     4bb6587 shipspeed should be in ship.c, not in config.c
     14bb27d Merge pull request #91 from badgerman/master
     4f962ae remove dead code
     000bdeb Merge remote-tracking branch 'eressea/master'
     45cb6f0 Merge pull request #90 from CTD1/Destroy
     3e4973d kill the unused EnhancedQuit feature, reducing the potential use of at_object by one more situation.
     ea035ac convert float values in at_object to integer where it makes sense. this feature is only used for the embassy_muschel turn, and I am tempted to kill it entirely.
     67881df parsing tokens when buffer is too small - skip the entire token. now with tests.
     78c03f8 Zerstöre als langer Befehl
     1ba7248 Merge pull request #88 from badgerman/parser-static-removal
     b27491e move atoip out of config (small helper) and test it. remove some unnecessary variables from laws.c
     5ebf05f additional tests for the parser. move more parsing code out of config.c
     c8b9044 rename to gettoken, use more widely, add a basic test.
     870d800 more getstrtoken() removal. remove obsolete argument to checkpasswd().
     5cdc85f start to get rid of getstrtoken(), which uses an internal static buffer and causes horrible bugs when called multiple times.
     0b58ca9 try to handle more potential errors
     c70676c Merge branch 'version-3-3'
    484e52d added a test: region owners can set PAY NOT <id> for empty buildings if they are in region_owner_pay_building.
    d7899a3 Merge pull request #81 from CTD1/BEZAHLE_NICHT_ID
    aa536a9 BEZAHLE NICHT ID
    fb0eb4d refactoring: moving plagues out of config.c cleaning up the code, moving chance into the random event code, it is not used by the plague spell (reduce signature by one argument)
    8971f59 move more things out of config.c. - lighthouses into their own module. - lastregion/firstregion into reports.c.
    bd6b976 add simple tests for pay_cmd.
    4097e43 DESCRIBE would crash if not given a description. Added a test for DESCRIBE UNIT.
    e04d002 Merge pull request #87 from badgerman/master
    921e570 Merge pull request #86 from badgerman/master
    4018aa2 Merge remote-tracking branch 'eressea/master'
    b3bec13 report the unit limit in NR and CR. this implements https://bugs.eressea.de/view.php?id=2055
    d67ecdb Merge pull request #64 from CTD1/Bauern
    c914c83 Grenze für E2
    cc09e95 Bauerngrenze angepasst
    7f39763 Konfigurierbar
    1ae44db Bugfix: Untote Helden bekamen keine Beute. https://bugs.eressea.de/view.php?id=1962

**TODO:**

    f6f193a Monsters should LOOT if the rules don't allow TAX.

    e9dda0d Merge pull request #85 from badgerman/master
    2966e1e remove igetstrtoken, a confusing helper function that was hardly used at all.

    da1d3c4 ongoing config.c cleanup: getid()
    e51811d Merge pull request #84 from badgerman/master
    83f0140 Merge pull request #83 from badgerman/master
    077af5c Merge pull request #82 from badgerman/remove-at-gm
    916271e gcc/clang want structs to be defined before used in an argument list
    bc8f8c7 gcc/clang want structs to be defined before used in an argument list
    1050daa remove strlist from config.c, move it to reports.c (where it is used primarily). this is not the best data structure there is, should replace it some day.
    2759114 remove unused header for an attribute that I do not even remember.
    2a3fdab remove the obsolete at_gm attribute. The code did almost nothing, and player-operated quests are no longer something I want to do.
    f11a4a2 Merge pull request #74 from eressea/version-3-3
    d770eec Merge pull request #80 from badgerman/bug-1924
    4b1ac68 let the snowman give items to other units. this fixes https://bugs.eressea.de/view.php?id=1924
    d6ce30a Merge pull request #78 from badgerman/bug-2052
    2a113bc Merge pull request #79 from badgerman/bug-2054
    c5774e6 also prevent monsters from studying unarmed combat if they cannot learn things. refactor the unit_can_study functionality into a separate function, we are now using it in multiple places.
    595dc35 bugfix: monster races that cannot learn skills, will not try to study. This fixes https://bugs.eressea.de/view.php?id=2054
    684f779 Merge pull request #77 from badgerman/bug-1660
    0645578 bugfix: could not GIVE to TEMP units. https://bugs.eressea.de/view.php?id=2052
    42d75c3 WIP: Familiars check for combat spells in the magician's list of spells, too. https://bugs.eressea.de/view.php?id=1660 This does not work, because set_combatspell later uses knowsspell to make sure the spell is one the familiar has.
    b506bed fix a crash in the parser for USE orders when no item name was given.
    d89d7cc Merge pull request #75 from badgerman/bug-1713
    27b1d55 enhancement: buildings without an owner report their lack of upkeep to the entire region. https://bugs.eressea.de/view.php?id=1713
    3ac4074 check for lockfile before running
    65b48a7 check for reports.txt before trying to send reports
    9d1b9d0 Merge pull request #73 from badgerman/master
    dca9d7e bugfixe give_cmd (cannot give more persons than the unit has).
    4ac7258 Merge remote-tracking branch 'eressea/master'
    dd87907 bugfix: making clones help with upkeep. https://bugs.eressea.de/view.php?id=1560
    9ac90dd bugfix: USE snowman did not check that the unit actually owned a snowman, causing a unit to have negative snowmen in turn 629 (exploit).
    455b3dc ignore obsolete "lua" attributes in ancient data files. fix a small bug in the mechanism for reading deprecated attrib_types.
    968304d Merge pull request #72 from badgerman/master

    a3099ed Merge pull request #71 from badgerman/module-rename
    3a1e4ab fix crash when a GIVE order has no arguments.
    a12958d Merge pull request #70 from badgerman/master
    f813653 fix the loading of chaoscount attributes that I broke in the refactoring.
    522633a Update wormholes to the module naming convention. - register = called before game is loaded - init = called after game is loaded - update = called after the turn, before reports are written
    a2c9877 Merge pull request #69 from badgerman/chaos-module
    5751a9b Merge pull request #66 from badgerman/getunit-refactor
    fcffb3d Merge pull request #67 from badgerman/version-cleanup
    0e7d0cc Merge pull request #68 from badgerman/remove-dungeons
    c4b898e remove some inactive #define macros and the code that goes with them. mostly rules that were experimental, but have made it into common use (not worth the effort of making them configurable).
    2da1d11 move chaos to a separate module (it is an old E2 feature)
    1c96c62 merge failure, try again.
    a8849f2 remove the obsolete dungeons module. I don't think this has ever been used, and it has fallen victim to entropy since it was first written. good riddance!
    0967cca remove even more obsolete datafile version support.
    d492487 remove support for versions prior to turn 572 (INTPAK_VERSION). reading anything prior stopped working some time ago, let's not kid ourselves. nobody needs to read those datafiles, they are more than 7 years old. less code is better. if access to these files is needed, check out an old version from source control.
    3d24764 Merge remote-tracking branch 'eressea/master'
    63f69ec add the test coverage for getunit. fix a bug where NULL was not returned when unit is in the wrong region.
    98994f2 remove the deprecated getunit function. fix the build, missing return value from give_control_cmd.
    481275a refactor: eliminate the getunitpeasants global variable. bugfix: it was possible to uncover stealth units with GIVE CONTROL.
    c02b6b0 Merge branch 'version-3-3'
    3d0f8d0 Merge remote-tracking branch 'eressea/master'
    ab71860 Merge branch 'version-3-3'
    1cce492 Bauern in leeren Regionen
    3865880 add a script to pull a branch and update submodules
    440d785 Add missing keywords, fix disappearing units.
    78f4dfa Rewrite the test framwework to report individual suites. Stop leaking CuTestSuite objects.
    cd70b86 fix escape_string mmeory corruption error. fix a number of small stuff that happens when loading very old data files (like 572).
    e1d5033 make tests more valgrind-friendly by not leaking memory
    4c5f4c5 test compiling on OSX
    e48b60a fixing my local critbit checkout.
    d7c2fc2 remove the R_UNIT resource. https://bugs.eressea.de/view.php?id=1945 assert that only items can be reserved.
    20c0dfb fix null-pointer crash (EMAIL order without arguments)
    aa01d9f fix clone effect message.
    e9e2950 fix extended merge problems
    2a8a233 remove accidental build.h file
    cfc0972 Merge branch 'version-3-3'
    20234ca lock files to prevent accidents. preview will only run if the turn worked out. cannot accidentally run in the game directory.
    c76ff2b create link to an eressea.ini before runnign tests
    d91cf53 Merge branch 'master' of github.com:eressea/server
    f7e9a2d build number update, because version 3.3 had a new release. really though, build numbers need a different system.
    eb457a0 Merge pull request #62 from badgerman/master
    252d7d6 Merge branch 'master' of github.com:eressea/server
    237f055 Print the full version number in the CR.
    a16f63f PROMOTE earlier in the turn, after GIVE and before PAY. https://bugs.eressea.de/view.php?id=1659
    eca081e fix reading old data files that had the backup password in them (storage submodule update).
    9c6b7af fix a bug in the eternath quest gates (re-running old turn sometimes needs this).
    ef415c6 Fix GIVE 0 behavior on oceans.
    ee4eb61 Merge branch 'master' of github.com:badgerman/eressea
    2151364 refactoring: getunitpeasants is an awful global hack, and I am pushing it out of give_men so I can eliminate it more easily.
    f166207 test giving too many and too few units. start moving give-to-peasants logic into its own function.
    33a5e0a test giving men to other faction. refactor give_men to return a message. major milestone reached: 200 unit tests.
    2a61dc4 prepare for give_men refactoring by writing some basic tests.
    ba23a8b Merge pull request #61 from badgerman/master
    1024dd5 Refactoring morale into a separate module. Not all of it yet, because it is inconveniently part of kernel/region.
    01877f5 cleanup, fix a TODO, eliminate dead code.
    0c54c7e always nice to eliminate a few TODO's and kill some bitrot.
    188e003 retrofit tests for alliances.
    9b56ccf cleaning up some alliance code, killing bitrot from WDW.
    4b9d4ac Merge pull request #60 from badgerman/master
    2c077c2 space savings: update data files, remove names from NPC units where their name is their race.
    0fead39 added a function that sets a monster's name to NULL if it is the name of its race. deprecate old rc_name function (renamed to rc_name_s) because it used a static return string.
    bde56aa eliminate unused variables, fix CI build.
    9394c43 units without a name will use their race as a default name.
    3428f40 load inifile in main, it is only used by the server. this should fix the broken CI build.
    b551edb refactoring: moving unitname to unit.c. also removing static-string some cruft from config.c.
    669712f rename race_ to _race, to follow the style guide.
    7bf395e Merge pull request #59 from badgerman/master
    b30de91 report volcano outbreaks in affected regions. https://bugs.eressea.de/view.php?id=2049
    7d52801 prevent an error when empty units get zombified to protect magic item loss
    3dd3761 prevent an invalid assert when undead heroes are magical
    66f733e Merge pull request #58 from badgerman/master
    6438d68 accepting Don's changes to the setup script. back-filling test for faction.get and get_faction.
    8553d9e Merge pull request #57 from badgerman/master
    4d329b8 fix missing get_faction binding, add faction.get()
    f7a2cf2 Merge pull request #54 from badgerman/master
    7b2d199 add missing file, fix factions that lack a locale.
    f92df41 monsters need a default locale, or their report will crash (thanks, Don!)
    7d51093 tests for entering ships (but not yet full coverage)
    64a2073 tests for entering buildings.
    0ab15a7 Merge pull request #55 from TomBraun/patch-1
    2fe40f0 Merge branch 'master' of github.com:eressea/server
    a5f14e7 Merge branch 'version-3-3'
    c20fb13 buildno.h name change
    1daccfc Update README.md
    efe2369 Merge pull request #53 from CTD1/Guard_and_Flying
    691b81e Merge branch 'master' of github.com:badgerman/eressea
    5b9eb90 refactoring: move all monster-related code into monster.c make some features depend on being NPCs, not monster faction.
    b8306d4 remove unarmed damage bonus rule
    f3cce58 smal fixes for Linux
    9d3b2f3 Flieger und Bewache
    ebd115b refactor of rc_specialdamage, and move it into battle, nothing else uses it.
    a28cbc6 loot refactoring and a small armor/shield fix.
    f55ab5f the build number is in a new file.
    7bebea4 Merge branch 'master' of github.com:eressea/server
    9c0a7c0 Merge branch 'version-3-3'
    09be841 Merge pull request #52 from badgerman/master
    85a5a43 writing reports should not depend on the monster faction, this is silly.
    e9084d9 when free_gamedata, also unhash all factions. speed up is_monsters().
    d1f7fb5 fix test for get_monsters(), nobody needs the function to ever return NULL.
    c8f2f33 clean up some dealings with monsters and NPCs
    49493fa fix typo in last commit. package is a standard lua module, not a good variable name. log name of script.
    143fab9 Some changes after talking to Don.
    61f675f critbit submodule update
    93e20ac clean up data files after tests are finished.
    6f0773a Merge pull request #51 from badgerman/master
    93cdec9 fix json test (null-terminate read)
    8912a59 fix json test. our fault, not the fault of storage
    4081480 upgrade to latest stoarge library with bugfixes
    7b47f5f Merge pull request #50 from badgerman/master
    dbf60a7 update to latest version of storage library.
    f623133 storage takes ownership of the FILE* (really need to change this API).
    16c03a8 typo broke gcc build.
    fecf3b0 bug 2041: group alliances are lost. added test coverage, too.
    d14a40b fix struct declarations.
    835b096 fix gcc
    b2140f5 refactor, move give_cmd into give.c
    38a0a02 refactor tests for giving, add test for GIVE HERBS.
    9a0268a bug 2042, pools not working.
    8c591a4 Merge pull request #49 from badgerman/master
    0b96cc7 fix previous commit
    59075b7 fixing the gcc build (switch warning)
    ecc3b1b Dragons re using the new LOOT command. Fixing the income message (missing ")").
    5dc9362 Merge branch 'master' of github.com:eressea/server
    2b596b4 Merge branch 'master' of github.com:eressea/server
    00ba553 Merge pull request #48 from badgerman/master
    eba75c5 Merge branch 'CTD1-loot'
    bbd4e31 Merge branch 'loot' of github.com:CTD1/eressea-server-bugfixing into CTD1-loot
    3673075 Merge branch 'master' of github.com:eressea/server
    14bcaf7 Merge branch 'version-3-3' Update build number
    59c1c23 refactor config.c, move the find* functions into the modules they belong to.
    27f9478 fix gcc build, forward-declare structs in the header.
    1af315e move magic out of kernel, into src. clean up/remove a ton of includes, especially of types.h (include in header if you need it, not in every .c file).
    81bfb59 refactoring modules, cleaning out the config.c kitchen sink.
    a29e6a7 fix segmentation fault in new assert (units without a faction)
    17e86ab Merge branch 'master' of github.com:badgerman/eressea
    af616b5 fix segmentation fault in test.
    5b6663c Assert that magicians are single-person units in a few places. Bug 2028 claims that this is not always the case, though I cannot prove it.
    483a2ba add missing tests for groups.
    1d7c193 more test coverage for resource pooling.
    2a77f77 Merge pull request #47 from badgerman/master
    6e24fe9 fix gcc build, ebable new test.
    9848ba0 fix gcc and clang builds: missing include
    997d1ff Fix some crashes that happened while debugging an old data file.
    8381551  fix backwards compatible code for at_permission.
    cf110d7 fix allies with null faction (to be resolved later).
    f27a77d refactoring: use add_ally instead of manually crating the structure all over the code.
    c8d5d52 add test for pool, fix a problem with (unused) feature that pools from allies.
    e9c13cc cosmetic changes, quick and easy assert to prevent too many magicians.
    aa4a934 add missing tests for contacting during a siege.
    526c561 some minor cleanup in laws.h
    fe5ea49 Merge pull request #46 from badgerman/master
    9f2d2e0 fix broken test that didn't like the new init_locale() requirements.
    6bd5201 read keywords from json configuration, use German imperative forms.
    f9c5d58 read json config file if available. missed an include, broke the build.
    0aec559 allow json config to contain a list of config files (includes).
    209776b Merge pull request #45 from badgerman/master
    b67d42b Merge branch 'version-3-3'
    0a1209d verify that my plan for making the German infinitive an optional alias will work.
    f788f19 fix tests that relied on translation structures being statically cached. clean up static cache, add test for German imperative (WIP)
    96d5544 Bug 2032: rename FIGHT back to COMBAT
    356697e improve test for attrib::nexttype correctness.
    eb1d73e basic test for tolower function.
    f4f9e74 Merge branch 'master' of github.com:eressea/server
    aadd937 update build number
    f069df2 Merge branch 'master' of github.com:eressea/server
    5854796 fix a crash when testing for the RESHOW ANY command. E2 crashed when no parameter was given.
    c337d3f Merge pull request #40 from CTD1/Fix-0001865-for-E2
    e4ab341 Merge pull request #44 from badgerman/master
    78db167 Merge branch 'master' of github.com:badgerman/eressea
    837227f PR code review comments.
    a09b53c Merge branch 'Autolehrer' of github.com:CTD1/eressea-server-bugfixing into CTD1-Autolehrer
    723a950 Merge pull request #43 from badgerman/master
    7e1cec3 Remove unused gmcmd attributes. use the at_deprecated feature that was built for this purpose. remove final external dependency on a_free in the code.
    539d267 fix a crash in E2 caused by the recent removal of FFL_TIMEOUT.
    5626abd refactor and kill dead code. indentation normalization, copyright update.
    a58afb9 added test for removal of atributes. refactor existing tests a bit, free up memory.
    b37e8ac add a test for attrib->nexttype. fix gcc build.
    8f57ada declare types (gcc failure).
    74a6bd7 additional testing.
    a86c2d8 Test: After a faction is eliminated, nobody should have it as an ally.
    1c8488f Wenn man 1/2 schreibt
    aa07c55 Auto Lehrer
    3d6c499 Fixeing GCC
    1c70755 Plündern
    88b9d3c Fix für Leere Gebäude
    27ddeb7 Merge branch 'master' of github.com:eressea/server
    cd470d5 fix string concatenation operator
    c6b6883 Merge pull request #36 from CTD1/Workingplace
    9c6e380 Merge pull request #35 from CTD1/Monster_EMail
    34c8071 Merge pull request #39 from badgerman/master
    ac65d83 test that empty factions are removed, but not monsters.
    440aca3 test special treatment for spells in remove_empty_units.
    559f1f9 Eliminate dead code: FFL_NOTIMEOUT. old feature for time-limited factions, not used anywhere.
    7df47fd remove bad configuration caching (TODO: cache inside get_param). move remove_empty_* functions out of config.c add basic tests for remove_empty_units (no special units yet).
    1d20e35 Merge pull request #38 from badgerman/master
    8d6a25d Merge branch 'master' of github.com:badgerman/eressea
    1c19a69 kill some dead code.
    352d947 debugging done, no need to be so verbose
    9742ee2 fix eressea.ini for travis, again
    e1b1f9e fix eressea.ini for travis
    c30a9bd travis debugging
    9ce9960 Merge branch 'master' of github.com:badgerman/eressea
    403c1ad fix errors and warnings that clang reports.
    cf71d66 fix travis build
    2b2fb2e Travis: install build prerequisites
    a18ea92 Travis CI integration
    76b2325 eliminate unused variable warning.
    7987b82 remove obsolete scripts and module definitions. a lot of these were from before the module rewrite, and duplicates of the new code.
    ce3e9cd Add missing test coverage for update_guards. Fix the weapon:minskill default.
    815cf3e Merge branch 'master' of github.com:badgerman/eressea
    bac3286 re-implement faction:add_message for Lua. only ancient xmas scripts were using it, but it's a useful function to have.
    61a1b6f useful scripts for setting up the game. fix silver->money in the build scripts. config.lua: load the game configuration reports.lua: write the reports for the (initial) turn
    fb32ebc segmentation fault in export when a plane has no name (default plane).
    077d7d8 cmp_taxes ruft regionowner() auf, und das hat ein assert, welches testet das die Regel für Regionsbesitz aktiv ist. E2 hat aber keine Regionsbesitzer. Ergo kann in E2 auch der Regionebesitzer nicht für Leuchttürme zahlen, der Eintrag aus config.xml muss da wieder raus.
    49128bd syntax error in configuration files
    595dc13 fix new harbor code, add tests.
    98b69dc Merge branch 'master' of github.com:eressea/server
    60cc3cc Merge pull request #37 from CTD1/Hafen2
    6f10ee8 Merge branch 'Hafen_und_Helfe_bewache' into Hafen2
    a78daad Merge pull request #34 from CTD1/Hunger
    232b935 Merge pull request #31 from CTD1/XML_config_changes
    d0d1ef5 Merge branch 'master' of github.com:eressea/server
    4527ffd refactoring and tests for wormhole module.
    c937f59 XML Option hinzugefügt
    911b93e Update faction.c
    3484acf Arbeitsplätze
    f89721e Monster Email
    9e5e7a3 Hunger und Segeltalent
    baffbbf Merge branch 'master' of github.com:eressea/server
    3fd4a29 rules.reserve.twophase für alle Spiele
    ee77a15 Häfen nur anlaufen mit Helfe Bewache
    80819ad XML Config
    41e8c13 I do not like contractions.


## Version 3.3

  > git log  upstream/version-3-3 ^9e81de406bec3dccf75a5c5b7f0d48054965b6c3 --pretty=oneline --abbrev-commit

    95d0b2a add current version of processing scripts fix a crash in checkpasswd
    50aa3cc backup with orders after the turn is done
    df3ce11 limit eternath gates to 1-person units, avoid crash
    786f5e8 backup the correct turn
    c98447b check for lockfile before running
    ded6cf1 check for reports.txt before trying to send reports
    1a888b4 fix lockfile handling by the cron
    b4e13b7 segmentation fault caused by free'ing battles twice
    f720525 add a script to pull a branch and update submodules
    9334677 make tests more valgrind-friendly by not leaking memory
    1864d1f backup correctly after each turn
    e5d5376 lock files to prevent accidents. preview will only run if the turn worked out. cannot accidentally run in the game directory.
    1a1ffd0 build number update
    01a5c19 Merge pull request #63 from badgerman/version-3-3
    3324ced Print the full version number in the CR.
    87eb206 fix permissions on build script
    06d5175 add travis build script to branch
    c046019 add travis configuration to branch
    13b443e fix crash (null pointer in make_cmd)
    1556c07 fix a crash when missing a token
    dc7cbd8 fix the quit command, asserting the wrong keyword (probably copypasta).
    f3e54e1 fix a crash when selling nothing. build 687
    adcd4ec increase build number.
    79c8c4a fix a crash when testing for the RESHOW ANY command. E2 crashed when no parameter was given.
    6c2429c Version 3.3 released, build 685
    139ff04 fix compilation warning on gcc.
    6873074 fix astral space special direction, vortex (translation issue).
    cbf9bb8 fix qsort in wormhole code. pointers are hard.
    3e829e2 support for itoab with smaller bases and larger numbers.
    8432a63 guess the ERESSEA environment if it is missing
    74582ae fix remaining getstrtoken uses without null-check.
    a5961d0 Merge branch 'master' of github.com:eressea/server
    da42fea do not need bash
    8b19d51 Merge branch 'master' of github.com:eressea/server
    7f0fdd1 added a test for a purely hypopthetical problem (issue 2032) in keyword parsing.
    d9e5357 Merge pull request #33 from CTD1/Monster
    b761cb5 Merge branch 'master' of https://github.com/eressea/server
    54cf4f4 Merge branch 'version-3-2'
    2875fdd Fixing Monsters
    37c459c Merge remote-tracking branch 'upstream/master'
    cf1f397 cleaning out config.c, there is too much code in there. rules should be in their own modules. here: upkeep is a concept all by itself, should have its own tests, etc. movement code should be in move.c. cleaning up some superfluous include directives.
    ae9ed99 fixing linux build
    e9abfc0 peasant blood should not have ill effects on non-demon units that are empty. This fixes http://bugs.eressea.de/view.php?id=1981
    c0230d2 In the game, there is only ever one special direction, and it is for the astral space. less XML, more code. cleaning up the special direction parsing a bit.
    932a615 refactoring: special directions into their own file (vortex.c). moving spells.c out of spells. figured that movewhere should be in move.c
    ecaeba3 add a test for the vortex special direction before touching that code.
    a9a0455 reorganized directory structure. flattening the directory structure, moving some modules to the src/ directory. making stealth a separate file, under test. more tests for some stuff.
    d435c13 adding more tests. test for build() test for scale_number() update submodules
    b321385 Merge remote-tracking branch 'origin/Bug-1525-and-1872'
    2ceeb0b fix errors that gcc finds
    2211111 Remove a German-only piece of text, to reduce the footprint of fleets in the report a little. Fix English score message in NR. Small fixes to meet Visual Studio warning level 4.
    e87b1cf an experiment to have deterministic sort order for known factions in the report.
    a303795 fix a bug in the escape_string function. remove static return variable from escape_string. add test coverage.
    920902f replace resource_type::_name array with a single string.
    4c00777 make race::_name a string, not an array of strings. add a test for rc_name.
    de5ef3f Merge branch 'master' of https://github.com/eressea/server
    7d17caf simple tests for build(). cleaning up the code to give it a common setup function. change the golem code to use flag, not hard-coded race. unify the golems, make code more readable, kill a block of unused code.
    a1a810a segmentation fault
    1c069da segmentation fault caused by new getstrtoken semantics
    86c2096 use full path to preview script from cron.
    5befbad Merge branch 'version-3-1'
    9db6826 remove unused static function, fix missing include for gcc.
    ad903e8 Merge branch 'master' of github.com:badgerman/eressea
    b458c88 Merge branch 'master' of github.com:eressea/server
    808f343 make getstrtoken() return null at EOL, kill init_tokens. init_order all the things! added a bunch of new assertions to cover for oversights. added some new tests for order parsing.
    ee2363a use init_order, it is better than the init_tokens+skip_token pattern. test for new_units. additional testing for init_order (renamed from init_command)and init_tokens. fixed a memory access error when kwd==NOKEYWORD.
    6b14eae Merge remote-tracking branch 'eressea/master'
    beacb85 fix MAKE TEMP, for real this time. I hate skip_token and all that stuff.
    e9ccc24 make previews always build from master
    dea20e9 New pre-release.
    fd46b25 Merge branch 'version-3-0'
    cc0b0ad added a test for addfaction. removing struct player, since it is not in use.
    73d3980 Merge pull request #29 from badgerman/master
    7b8deee fixing my local checkout, I found some changes?
    acfe72f add a test for get_monsters(). I want to make sure I don't break this in the future.
    e69fb78 Monster attackieren keine Einheiten in Gebäuden.
    3fde10d Configurable monster attack chance, default to 40%. E3 chance to attack is only 10%.
    bc1a762 Merge branch 'master' of https://github.com/eressea/server
    01f35a2 static code analysis results
    408febe Merge branch 'master' of github.com:eressea/server
    308b5ca Merge branch 'master' of https://github.com/eressea/server
    59ccf23 Repair MAKE, which broke when I changed MAKE TEMP. You can now also write MAKETEMP as one word, and we treat it that way. Added unit test coverage for MAKE order parsing.
    a289eee Merge branch 'master' of github.com:eressea/server
    f8ad9e9 Fix some English message translations. clean up and improve some scripts, too.
    56ea4ec this file is executable
    99124f3 Merge branch 'master' of https://github.com/eressea/server
    8f09ab7 fix display of alliance status, some English translation hiccups.
    cef068f cut the number of allocations for order-data in half. started writing a test file for orders.
    ee20269 Kleiner Fix bei den Regionen


## Version 3.2

  > git log 9e81de406bec3dccf75a5c5b7f0d48054965b6c3 ^7b3a3815008e9c7aaa01dcac7ef59a04ff05384a --pretty=oneline --abbrev-commit

    9e81de4 version 3.2 remove regatta plane, it crashes all of a sudden. why is there a use of init_order here? that is a future feature.
    2246ce9 segmentation fault caused by new getstrtoken semantics
    87720c2 segmentation fault
    f1d78b4 fix null-pointer crash.
    b2dc6a3 fix MAKE TEMP, for real this time. I hate skip_token and all that stuff.
    1dcb14c Revert "silver has a weight of 1: http://bugs.eressea.de/view.php?id=2013"
    8d30d73 fix preview script sending to testers.txt
    a84e628 Repair MAKE, which broke when I changed MAKE TEMP. You can now also write MAKETEMP as one word, and we treat it that way. Added unit test coverage for MAKE order parsing.
    aed64a7 cut the number of allocations for order-data in half. started writing a test file for orders.


## Version 3.1

> git log 7b3a3815008e9c7aaa01dcac7ef59a04ff05384a ^9940025a964c47c6c4fec8c23e810eccbcaa0223

    7b3a381 increase version number to 3.1 log an error when trying to create an order for a disabled keyword monsters might be trying to TAX in E3?
    bd8d28c reduce E3 chance to attack to zero for turn re-run
    68fc4df Configurable monster attack chance, default to 40%. E3 chance to attack is only 10%.
    fb7c8a8 add a test for get_monsters(). I want to make sure I don't break this in the future.
    5c7b93d Monster attackieren keine Einheiten in Gebäuden.
    b385bfc Merge branch 'fixes-891'
    138a4c1 properly create missing monster faction when spawning dragons. remove cached monster faction (static). Conflicts: 	src/kernel/faction.c
    bb9d59b read turn file before sending
    d880de0 fix preview send script
    8803a9e properly create missing monster faction when spawning dragons.
    90ec28f fix missing monster factions.
    fa52bb4 pointless assert triggers when new units are created and placed. spawning dragons was causing this to fail.
    9587e9f remove unused variables
    2fd085d Merge branch 'master' of https://github.com/eressea/server
    8cc4a53 cron for eressea previews
    c79dd33 smarter processing of MAKE TEMP. the order gets its own keyword. parsing is hard - composite commands are an anti-pattern. this eliminates a lot of unnecessary mallocs for pushing/poping parser state.
    41d42fa localization of alliance status "ALL". fix for https://bugs.eressea.de/view.php?id=1993
    643e2bc Merge branch 'CTD1-Bug-1525-and-1872'
    61ebd1d fix accidental assignment instead of comparison.
    fa0c999 Merge branch 'Bug-1525-and-1872' of github.com:CTD1/eressea-server-bugfixing into CTD1-Bug-1525-and-1872
    158d4f8 MSVC: compile cleanly with level 4 warnings
    804734d MSVC: disable level 4 warning C4100 for tolua-generated code (unused variable) make a single object from all generated binding code. this setup is unusual, but easier to maintain.
    7dd8695 Bewegung durch Region blockieren
    ff73358 Some tiny errors that slipped through Visual Studio's warnings.
    dafe71f micro optimizations. removing a lot of mallocs through strdup  by replacing getcommand calls with get_command, which takes a buffer. only one left. removing mkname calls with a static buffer for keyword-tokens. commit the schema file I had lying around.
    9ca206e remove reference to thieves and spies from this spell for non-E2 games. this fixes https://bugs.eressea.de/view.php?id=1548
    7eb2161 Adjust the weight of young dragons to be less than regular dragons. This fixes https://bugs.eressea.de/view.php?id=1677
    38352ef add the build number to saves. this should make future debugging sessions easier, telling us what bugs were or were not fixed at the time of an incident. added a test to make sure data file can be read/written, and at a minimum, sets global data-version. also clean up test framework a bit, and introduce a helpful macro.
    911992b silver has a weight of 1: http://bugs.eressea.de/view.php?id=2013 this broke when I replaced the new_itemtype function. I owe a test for it.
    bdbffba Fixing Merge conflict
    6afd8ab Merge remote-tracking branch 'upstream/master'
    a1225a1 Merge remote-tracking branch 'origin/Feature-1865'
    dfec8d8 Merge remote-tracking branch 'origin/Verlasse-zu-spät-in-Befehlsreihenfolge'
    d546065 Merge remote-tracking branch 'origin/Piraterie'
    f45b16e Merge remote-tracking branch 'origin/Bug-1938'
    13e544a Merge remote-tracking branch 'origin/Bug-1857'
    0e8126f Merge remote-tracking branch 'origin/Bug-1664'
    df1a4b5 Merge remote-tracking branch 'origin/Bug-1516'
    4449715 fix missing curly brace, indentation. hope I got this right.
    77f126a Merge branch 'CTD1-Feature-1865'
    b6f627a Merge branch 'Feature-1865' of github.com:CTD1/eressea-server-bugfixing into CTD1-Feature-1865
    233f707 Merge remote-tracking branch 'origin/Bug-1610'
    0a4962f Published a new release.
    206e0a2 Accidentally deleted initial path logic. This code is important for bootstrapping the LUA_PATH
    f0ac736 map script needs to set up the script folder.
    b0203a2 fix iniparser build
    91ec503 fix the mapper script. 1. move xml configuration reading to a separate module, it's compliated. 2. move the map file to the main scripts folder.
    6fbb9b4 modifying ini file from setup script
    ca64be7 setup script to install the server
    52a235b make clean, to remove emacs backup files
    04be680 refactoring the pre-release script.
    3c2ae7c preview script and logging cleanup
    130f640 No christmas trees in E4 - Bugfix for http://bugs.eressea.de/view.php?id=2019 - removing some old tests
    45a1668 logic fix for FOLLOW (if we are not following a ship, and cannot see the target unit, then exit).
    53a5314 Fix für E2
    fe0ff71 E2 fähig gemacht
    90cf6d8 replace strstr
    8dd4b78 fix gcc error
    3767957 indentation + whitespace changes
    1918f56 indentation + whitespace changes
    bf4bda3 Bug 1610 FOLGE SCHIFF und andere lange Befehle
    f33de38 Piraterie repariert
    0d0aad5 Abtreiben Unabhänig von Wahrnehmung
    549a4fb Bug 1857 abtreiben trotz leuchtturmüberwachung e2
    13ba2b8 Merge pull request #24 from CTD1/Bug-1610
    1470b56 Merge pull request #23 from CTD1/Piraterie
    cad8299 Merge pull request #22 from CTD1/Bug-1857
    75e98ae Merge pull request #20 from CTD1/Bug-1664
    b92c51d Merge pull request #19 from CTD1/Bug-1516
    b3a58c6 fix tabs
    500e24d Merge pull request #18 from CTD1/Bug-1938
    224a08a Merge branch 'CTD1-Verlasse-zu-spät-in-Befehlsreihenfolge'
    1bd7843 Merge branch 'Verlasse-zu-spät-in-Befehlsreihenfolge' of github.com:CTD1/eressea-server-bugfixing into CTD1-Verlasse-zu-spät-in-Befehlsreihenfolge
    e6a162e Merge branch 'CTD1-Bug-1803'
    95dae12 Merge branch 'Bug-1803' of github.com:CTD1/eressea-server-bugfixing into CTD1-Bug-1803
    c49c3af Bug 1610 FOLGE SCHIFF und andere lange Befehle
    7ac56b3 Piraterie repariert
    906dd45 Abtreiben Unabhänig von Wahrnehmung
    37e0226 Bug 1857 abtreiben trotz leuchtturmüberwachung e2
    1af9a9a delete old tests folder (moved to scripts/)
    91eead0 fix test runner
    b839fcc Merge branch 'master' of github.com:eressea/server
    9606675 remove unnecessary print
    d2bee4e new test script, rule-independent tests.
    8b9f344 Fixing server crash
    6889f18 Merge branch 'master' of https://github.com/eressea/server
    7348ce6 add config.path parsing to a module of its own.
    405c63f this old race alias stuff has been dead code for years.
    b90b744 removing unused RECRUIT_CLASSIC option. Dead code is dead.
    71056cc in Lua 5.2, table.getn no longer exists
    afd4128 config file reading based on game name and install location.
    ebe078d replace backslash with forward for unix-style paths
    9cb0deb Eressea tests, rewritten
    7d9442d missing include
    d446561 deleting the core directory.
    51356b0 Feature 1865 leere unterhaltspflichtige Gebäude
    64ef711 Use two-phase RESERVE in regular process_orders
    7d64046 Bug 1664: Obwohl kein Holz vorhanden ist, kommt die Meldung, daß der Unterhalt für die Schmiede gezahlt wurde
    246a92f Bug 1516 Trotz Reserviere, Pferde abgegeben.
    8aa356d Bug 1938 [E3] Magiepatzer kaputt (auraverlust statt kostensteigerung)!
    bd2809a removing the core directory (moving to res and scripts). it's from when open-source Eressea was limited, and we no longer need the separation. JSON configuration for ship flags.
    db6179d Betrete vor dem Kampf
    03b69cc Verlasse wurde erst nach dem Kampf ausgeführt
    964c03e Bug 1803 RESERVIERE ALLES tut nichts
    44c89e2 Lua module rewrite, part deux. rules for E3 and E4 some missing files.
    d994caf Merge branch 'master' of https://github.com/eressea/server
    d9457a2 rewrite of the Lua module system. At this time, only E2 is working. Fixing a lot of old code (monster is no longer id 0). package.paths configured from eressea.ini install directory configured from eressea.ini moving building_action into a seaprate module (it's deprecated)
    46ab9e7 version 280 installed in production
    1342b62 Merge branch 'master' of github.com:eressea/server
    e048e86 Merge pull request #15 from CTD1/patch-bug1690
    955a572 code review changes
    10e08ab Merge pull request #14 from CTD1/master
    67cf73d update ini files so tests will pass again
    44327d9 setting the rules directory with -r (overrides config.rules from eressea.ini)
    30e9565 update config files to use game.rules from eressea.ini. ToDo: set rules from command line with -r
    2bec7e2 save game id in the data file, not name of XML file
    4670767 Bug 1690: [E3] +1 Bonus für Zauber von Elfen im Wald
    5120716 allow reading the configuration from a different directory (-c dir).
    af73c6d Output a message, give feedback about keys used. Remove unused variable.
    018d4ca fix quest keys to work again. add a function to walk borders with a callback.
    13165f2 Move quest objects to the module that uses them (museum portals).
    d7803eb trying to fix the museum. WIP.
    2a95c5c new server release
    956efc4 new two-phase reserve for e4
    2eda403 Merge branch 'master' of github.com:eressea/server
    e44d4aa implemented a suggested change to RESERVE. http://bugs.eressea.de/view.php?id=1675#c5240 new setting "rule.reserve.twophase" reserves from self first, before reserving from others. fix a crash when trying to flush logs and there is no logfile.
    fbe9822 mpve sceipts tp the roght place.
    9d102fd BUG 1786 Fehlschlag ZERSTÖRE Gerüst
    4cfa1ec Bug 1755 Beschworene Skelette mit Ausdauerproblemen
    5458fce install configuration files
    a4675c6 installing resource files through cmake.
    4506bff new server version installed.
    4c46526 fix code to work with gcc, move init_locales() outside of util.
    97de950 Merge pull request #13 from TomBraun/master
    ae23879 Merge pull request #12 from CTD1/master
    1500bca REKRUTIERE RASSE funktioniert nicht (Bug 2012) http://bugs.eressea.de/view.php?id=2012 init_locales must not be called before races have been configured. make jsonconf initialize translations handle missing strings in translations, log errors.
    5e2c565 Falscher Magischer Beutel bei Gewichtsberechnung
    19ce861 Change umlauts in the german comment
    3ac22cb Merge remote-tracking branch 'eressea/master'
    3bd6395 Klammern vergessen
    722be02 Merge pull request #11 from CTD1/master
    700a88f Umlaute in Kommentaren
    aae6ac3 Bug 0002014: Zwergenausrüstung kann nicht hergestellt werden
    6987c61  Bug 0002014: Zwergenausrüstung kann nicht hergestellt werden
    38a7548 BUG 0001980: Gegener hält Burg obwohl alle geflohen sind!
    41f7f43 Merge remote-tracking branch 'eressea/master'
    2253296 CMAke 3.0 has been released, and it installs to a new path.
    c1c0689 Merge remote-tracking branch 'eressea/master'
    acb0cd7 installed build 677 in production, increase build number to 678
    b2b35fd add a test for the E3 reduced give quota. foreign units receive only 50% of silver given to them.
    896681e print log errors after runnign tests
    68d9601 a new method for finding out that a unit died in battle. turns out, a unit can have 0 people without dying or being a TEMP (GIVE them all away, then RECRUIT more).
    4d173cf if a unit is empty, and not a TEMP, then it is dead and cannot recruit. This fixes http://bugs.eressea.de/view.php?id=2010
    9e2e7bf test giving silver from the pool
    fdae518 also read the extended race::ec_flags from JSON configuration.
    88f9d24 Revert "use race::flags|RCF_NOGIVE instead of race::ec_flags|GIVEITEM" E3 Tests (GIVE) did not pass.
    5ec3f5b use race::flags|RCF_NOGIVE instead of race::ec_flags|GIVEITEM None of this has tests, it'd going to be years before a change like this can be made without fear D-:
    b21cb8f Simple test for rules.give (there are many more, can_give deserves a test to itself). The more tests I write, the more I hate the infrastructure for them.
    b9b627a refactor setup for economy tests. rename can_steal->check_steal for consistent naming, check_give->can_give, too.
    f14264e test coverage for can_steal. add a default message for when no messages are loaded, so that msg_feedback/msg_message doesn't return NULL when XML has not been laoded. initialize some core stuff before running tests (there probably needs to be more).
    072f927 replace RCF_CANSTEAL with RCF_NOSTEAL for less confusing default behavior.
    5b437c5 Replace RCF_PLAYERRACE with RCF_NPC, it's the less confusing default for tests.
    4a8707b fix a fall-through in jsonconf causing an error message. add tests for pool, not working because of missing GIVEITEM on JSON-configured races (TBD).
    587df7f Migranten-Konversion gibt es nicht mehr. http://bugs.eressea.de/view.php?id=1502
    d743d32 bind "blocked" flag for Lua (bug 1922). remove unused region-flags.
    d5e9899 remove battle statistics, the flag is not set anywhere, and I have not used them in ages.
    37be445 Merge remote-tracking branch 'eressea/master'
    21d4d1f Solve same conflicts with eressea/server  manuale
    1c3e516 Update eressea.lua
    990b650 Fix BUG 0001976 http://bugs.eressea.de/view.php?id=1976 Check that only buling owner set k_pay disable If other unit inside the building set k_pay disable it have now no effect, before only fraction was check
    9930324 Change test for bug 0001976
    5011d3f some touching up to the new test here
    783df84 BUG owner of a building can't enter ship If owner of a building want to enter a ship or other building, he must first leave the bulding. Commands are "leave" and "enter <ship/tower> <ID>". For buildings was that OK but not for ships. The building owner was inside the region after that commans and not in the ship.
    8fc137d Expose the "working" flag for buildings to Lua. Test working vs. unpaid harbour landigns with a ship.
    26d6808 read building-maintenance requirements from JSON.
    e0ee82e Do not default newly created buildings to being maintained and working (do that in the create order instead). This was mucking up one of the new tests.
    8803b9d accept fix server don't configure changes are now in configure fille
    cbdf486 Merge remote-tracking branch 'eressea/master'
    f51e5f9 strip down the configure script to do only configuration, not builds. remove distcc support, because I do not have it set up anywhere I can test it.
    dd408da resolve naming conflict on windows.
    918ab39 BUG owner of a building can't enter ship If owner of a building want to enter a ship or other building, he must first leave the bulding. Commands are "leave" and "enter <ship/tower> <ID>". For buildings was that OK but not for ships. The building owner was inside the region after that commans and not in the ship.
    ccbcf14 Merge branch 'master' of github.com:eressea/server
    f505ae8 copy names of callbacks when registering them
    1623758 introducing new callback system
    90120ee stop side-effect of cd - at the end of these scripts
    22c5b4d Merge branch 'master' of github.com:eressea/server
    2aaabc0 let s/cmake-init take care of mkdir, not configure
    b5439a1 fix line/column calculation for JSON Errors. + start building a test for http://bugs.eressea.de/view.php?id=1692
    91a776c begin configuring spells from JSON
    6639fbb Change test for bug 0001976
    98354ef Merge remote-tracking branch 'eressea/server'
    b70fc76 Fix BUG 0001976 http://bugs.eressea.de/view.php?id=1976 Check that only buling owner set k_pay disable If other unit inside the building set k_pay disable it have now no effect, before only fraction was check
    ee1d97d remov e the old recycling quota, it was always 0.5 everywhere, and a silly feature..
    6e825d5 Merge remote-tracking branch 'eressea/server'
    54a3c2e recycle quota is always 0.5 in every game, no reason to toch this.
    927ada9 improve construction data in JSON. test castle naming function
    2bb41b1 Server can not configure mkdir -p $BIN_DIR is allready done in configure file the effect is that file configure create the build directory and in this directory file cmake-init create another, go inside and don't find CMakeLists.txt
    e39336e move declaration to top of block
    5e356bc Merge branch 'TomBraun-master'
    7a6b237 Merge branch 'master' of github.com:TomBraun/server into TomBraun-master
    9dcf5bb fix a crash for invalid race enums
    12661fc new_itemtype has been replaced, delete it.
    22f64ab caching get_race() calls
    c3dfbde eliminate new_race array in favor of a function (TODO: make it fast)
    11a2647 appearance is something only items have, so move it to item_type
    2a00301 unused variable
    062ba71 fix reading items in xmlreader (still has no tests)
    5d32896 rt_register is no longer required, new_resourcetype replaced by rt_get_or_create.
    95929a9 we are about to remove rt_register, but not quite yet.
    773f376 eliminate cb_items
    7ee6f04 reduce use of cb_items, because we want to remove it.
    7249630 Eliminate some Visual Studio warnings, rename itemnames->resourcenames.
    16be68a Merge branch 'master' of github.com:eressea/server
    28d2984 disable castle tests, they aren't good yet
    2e4addd Merge branch 'master' of github.com:eressea/server
    2af434c installing build 676 in production
    1000c1f random encounters in land regions only (nobody will ever enter a firewall, and astral plane shouldn't have it either)
    6bd2b3b add a test for stone golems building castles. fix a bug when stone golems use themselves up.
    0187567 disable castle tests
    a48cca5 building naming function configured from JSON (this needs work). started writing tests for castles.
    ba53c90 Release/Debug builds support
    612dfea Merge branch 'master' of github.com:eressea/server
    89e7a78 added some tests for building buildings.
    c31c436 change u->number >> 0 to  u->number>0
    34ce9a0 JSON configuration can read strings, with test.
    9cf03d0 missing compilation unit
    9e21f1d Merge branch 'master' of github.com:eressea/server
    9b01b71 config returns a value, so we can assert corrrect JSON syntax
    7012740 testing rules for riding
    b346788 Merge remote-tracking branch 'eressea/server'
    39f7835 Merge branch 'master' of github.com:eressea/server
    06d9218 option for release builds
    68aa903 make tests pass through valgrind introduce more #ifdef LOMEM to bitfield structs.
    c5cf8bb add some asserts, chasing a valgrind message
    5e83561 fix weight calculation, uninitialized value
    dba51bf remove duplicate handling of "speed" attribute in JSON add weight and capacity in this test (still broken)
    6ced596 Chang "git submodule update --init" with "clone --recursive"
    99da4de Define "pf_generic cast = 0" and  "pf_generic fumble = 0" early Visual Studio 2013 express don't compile without errors if this definition comes to late.
    be4e02c Merge remote-tracking branch 'upstream/master'
    d0e2ad5 tests for basic movement
    12e1597 read weight, capacity and flags of items
    af77a1d speed up float params, exploiting alphabetic sorting
    07d10d9 add tests for get_param functions
    50ff812 Add test Iron Golems now use the corect number of iron. Test also Iron Golems can now create dwarfen only items (makes irongolems usable for dwarfs)
    d4fdddb Iron golems can now create dwarfen only items (makes irongolems usable for dwarfs)
    0400bca Iron and Stone golems now use the corect number of stones / iron. 0001946: Eisengolems stellen keine Waren her http://bugs.eressea.de/view.php?id=1921
    fa9ac18 Test a bug that crasehed the server when Stonegolems created a new building and the whole unite was consumed during this process (could not enter the new building as no one was left in the unit)
    84fb776 Fixed a bug that crasehed the server when Stonegolems created a new building and the whole unite was consumed during this process (could not enter the new building as no one was left in the unit)
    a75d91f remove the last of the static item_type variables.
    31c0e5c read items from JSON, with no properties yet
    92f43a7 eliminate it_find calls, replace it_find with something backed by rt_find
    9d24c3c testing resource caching
    dc8a8cd rt_find -> get_resourcetype optimization
    d581737 optimization: caching resource types in get_resourcetype. eliminate some it_find calls. eliminate static variables, they make testing hard.
    98470ac Merge branch 'master' of github.com:eressea/server
    958c04a Merge branch 'stm2-fix_block_movement'
    a0c1d4a Merge branch 'stm2-fix_block_movement'
    7adb849 Merge branch 'fix_block_movement' of github.com:stm2/server into stm2-fix_block_movement
    77ee0b7 remote the item_t enum for good
    73da14e getting rid of the olditemtypes[] array reduce use of statics reduce use of item_t enum
    740b646 fix keywords
    1444ee5 kill XEBALLOON etc, fix some strings
    2c83123 Added a test for expensive skills. When resetting the game rules, make sure basic resources (money, hp, person) are initialized.
    43dc69d copy/paste error
    d9972a9 call init_skills when not using JSON config
    762f1e4 integration test for STUDY.
    bfadc49 add JSON configuration to skills, and tests
    46f6628 remove obsolete commands (PRAY) and parameters
    198e95d slickedit project updat
    bff25f3 move skill_t into a separate file, give it unit tests. name functions the same as we did for keyword/direction earlier. to do: json configuration and lua test.
    ceabbeb switch remaining flags from unsigned to int.
    e4fa797 Merge branch 'master' of github.com:eressea/server
    46f6849 eliminate debug message
    eb56791 forgot to init the bindings for game.pkg next problem to solve: skills
    3625ba6 remove static variables optimizations, they create global state that is bad for testing
    59b0f0f testing coasts, and that ships will only sail into terrains that's allowed.
    8166519 add a list of valid coasts to ship definition in JSON. fix endless loop in error-line counting.
    6788d55 remove parameters for old PRAY command. Add an eressea.game module to Lua bindings.
    0484552 fix missing keywords for GIVE
    b6b790d add a config.reset function to clear configuration state before tests.
    0675c50 keyword lookup macro
    5c78a38 cleaning up terrains, reading race flags from a JSON array
    3392856 finally have all the scaffolding to write a test with ships. configure terrain flags from json. ships are always allowed to enter SEA regions.
    b40ddae add test for keyword aliases, add keyword to strings for reverse lookup
    0af5e96 Renaming keyword tokens to English.
    27374a9 put keywords into a namespace before giving them english keys (tbd).
    249a439 read keyword translations from JSON configuration.
    645a7fc fix keyword translations, they use critbit, not tokens
    6a20594 renamedtest files in the rest of the makefiles, too. oops.
    125fd51 rename test files. add tests for keyword.c, incomplete.
    c8dc6be rename get_keyword, because something else should have that name.
    64e0c22 directions can now be read from json configuration. rename a couple of functions for more consistency across modules.
    a144417 remove reference to former GM command (I killed it last week)
    acbef7a fix missing locales initialization
    a9f0538 keyword_t and direction_t are moving into their own module. direction parser gets new initialization function, for use in jsonconf later. add unit tests for directions.
    812cb98 begin binding locales (need to init_locales in the right place, still). fix indentation in some places. add some assertions.
    24dc006 fix json config for terrains, some other stuff.
    2033aab new test suite, moving to new directory.
    e27bde0 bindings for error logging, phase 1. better error reporting for json parse errors.
    97c17b1 Merge branch 'master' of github.com:eressea/server
    6e56c56 read ships from config file (only very basic) and create them in a lua test.
    5a82350 fix broken xmlreader after most recent cahnges to race/ship_type/building_type creation functions.
    d503937 working on making json config understand ships and buildings. new tests in progress. remove giveitem.c attribute, the name clashed with a trigger, and it was only part of an arena that is gone from the game, I think.
    30c1b0e new lua test framework, work in progress.
    b84bf7b add json configuration parser to lua bindings.
    8d2df36 clean up indentation. fix duplicate header guard names.
    fa98528 remove old SQL patch code, we have sqlite now. rearrange the SlickEdit projects.
    28726e2 update cmake to compile without sqlite3, curses or libxml2 installed.
    2578a15 remove gmtool from static lib
    9605fe2 add a version number header for release management. add build number to creport.
    42a86fc make sure that the skill bonus for races is signed, even on ARM where that is not necessarily the default.
    bbc0efa slickedit project files
    3dda5d3 apply USE_LIBXML consistently, so tests can be built without libxml2
    a10ccac Merge branch 'master' of github.com:eressea/server
    a304b98 remove archetypes, they are not used by any existing game. make compiling with libxml2 optional (USE_LIBXML2) disable xml reports
    3750738 remove archetypes, they are not used by any existing game. make compiling with libxml2 optional (USE_LIBXML2)
    3c4b6b9 rename message.[hc] to messages.[hc] in kernel because of naming conflict with util/ begin json config files (WIP)
    dceff48 json config files, beginning with races
    f43d8a3 remove old gamecode-diabling logic it was old, and not in use.
    58fa2d4 Merge branch 'master' of github.com:eressea/server
    395410d formatting (80 characters per line is good) new chapter on studying skills
    dc3eea0 take best unit and count amulet at most once for guards blocking movement
    115d3a8 some specialized equipment
    fa25636 eliminate kill_nonstarters

Report 897 (E2) / 276 (E3), Okt 2014

### Important changes
* hunger reduces sailing skill less than other skills
* Monsters may attack again
* monsters don't attack units in buildings
* when a unit travels through a region that is guarded by an unfriendly faction, the chance that it is stopped depends on the number of allied and non-allied units guarding the region; the chance is increased for swamps, glaciers, mountains and volcanoes; it also depends on its stealth skill and the unfriendly factions' perception skill (if applicable). If the owner of a castle is also unfriendly to the traveler (no help guard) this will improve the chance to stop the traveler depending on the size of the castle.


#### prior to 3.1
* RESERVE ALL works
* FOLLOW SHIP is a short(-ish) order now, just like FOLLOW UNIT

### Hotfixes
* CR now contains a version number
* various stability issues
### Changes

## Version 3.3.685
* fix astral space vortex
## Version 3.2 (build 684)
* no major changes
## Version 3.1 (build 683)
* monster attack chance disabled
* monster attacks restored
* monsters don't attack units in buildings
## Build 682
* region owners now pay maintenance for lighthouse and get the report if there is no unit in the lighthouse  (not active yet)
## Build 681
* FOLLOW SHIP is a short(-ish) order now
* fixed PIRACY
* lighthouse reduces drift chance to 0
* change unit order for VERLASSE/GIB KOMMANDO
* fixed RESERVE ALL
## Build 680
* fixed resist magic spell ("Schutzzauber")
## Build 679
* units keep their own stuff when reserving
## Build 678
* fix fleeing units getting control of castles
## Build 677
* fix iron and stone golems
## Build 676
* fix guards stopping enemies
## Build 675
* display build number in CR
