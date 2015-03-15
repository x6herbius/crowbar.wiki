# So, why write a new editor?
Back in 2013, [Valve dropped the content pipeline update for Team Fortress 2,](http://www.teamfortress.com/post.php?id=10519) completely changing the way in which the game's assets were stored and loaded and predictably [breaking compatibility with the development tools.](http://forums.tf2maps.net/showthread.php?t=21103) Although much of the community was braced for this change, [some making alternative configurations within the Source SDK](http://forums.tf2maps.net/showthread.php?t=21166) in order to continue creating content, the period of waiting for Valve to update the tools was not made any less frustrating in the meantime.

This dependency on publishers to fix or improve tools, which may or may not be high up on their priority lists, became the original driving force behind the mission of the Crowbar editor. Alongside it, flaws with the Hammer editor - whose core interface and methodology has remained largely unchanged since [Valve acquired its original developer for work on the Half-Life series](http://quakewiki.org/wiki/Worldcraft) - motivated changes to the way users interacted with and manipulated objects within their maps. Valve's iterative _create-test-refine_ methodology implied that abstracting away from low-level details into more conceptual tasks (like "move this arena" or "widen this corridor") might help improve development timeframes considerably, and the plethora of user-made tools that supplemented the development pipeline - [content packers,](https://developer.valvesoftware.com/wiki/Pakrat) [game asset browsers,](http://nemesis.thewavelength.net/?p=26) [prefabricated object group libraries](http://forums.tf2maps.net/showthread.php?t=4674) and more - suggested that a modular, extensible editor that could cater to all of these requirements and more would be a valuable tool that would encompass and streamline the process of creating a map, from inception through to release.

# The goals of the Crowbar editor
Considering all of the above issues, the over-arching goals of Crowbar are:

* **To remain free and open-source for its entire life cycle.** For community-centred activities like custom game content creation, it is important that the game community itself has as much control over the process as possible.  Keeping Crowbar free will allow it to be as accessible as possible for end-users, and keeping it open source will give content makers complete control over all of the editor's functionality.
    
    It's important to note that open-source, specifically, eliminates the commitment of a given game's original developers to maintain their editor's compatibility with their game. If compatibility breaks, inquisitive or dedicated users (and game enthusiasts are frequently both) can set about fixing the problem, rather than being reliant on the official developers for a patch.

* **To be multi-game.** To be truly extensible, the editor should not centre its compatibility around one particular game; rather, it should be able to create content for as wide an array of games as possible. At the current time Crowbar will focus on games whose levels have a BSP-style architecture (ie. with world geometry explicitly defined by planes and volumes); in the future other level styles may be considered, depending on demand.

* **To be cross-platform.** Ideally, the editor should be able to run on any desktop platform that the games it caters for can run on. Since the Source engine has expanded to include Windows, Mac and Linux, these three platforms should act as a minimum compatibility baseline.

* **To provide an efficient methodology for creating levels.** If map development is streamlined, tests can be run more frequently in order to gather more information and identify subtler bugs and targets for improvement, and so the time taken to realise an end product can be significantly reduced.
    
    This leads to the first of the Crowbar editor's core philosophies, **abstract and automate,** which is explained in detail later.

* **To provide flexible editing depth.** Although abstracting away from the basic geometric operations can help speed up tasks, the editor should also allow the user to work at a low level if they require it. Wherever possible, the editor should provide advanced settings to allow users to precisely tweak operations to their needs, and should make a set of low-level tools available for fine-grained editing.

* **To cater to the entire mapping process, not just building worlds.** To make administration tasks, such as adding custom assets or packaging them within a finished map, quicker and simpler, the editor should provide functionality to automate these processes.

* **To be modular and extensible.** While the functions within the Crowbar editor should cater to a wide variety of user operations, it should also be customisable and able to be tuned to a specific user's needs. This includes making support available for custom game asset types, compile tools, editor plugins and other utilities (eg. texture or model browsers), control over the stages of the map compilation pipeline, and scripting and macros for automation of common or bespoke tasks.

# NEXT
Continue from here.