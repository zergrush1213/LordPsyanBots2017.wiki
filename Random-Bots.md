<h2>Random Bots</h2>

<p>
Starting from LordPsyanBots R01 a new feature is available: <b>Random Bots</b>. 
</p>
<p>
When you start the server for the first time a set of accounts and random characters will be created (50 accounts x 10 characters by default). Then a random sub-set will be extracted and all those characters in the sub-set will be randomized in level, spells and equipment, then logged in at random place of the world after the server is started.
</p>
<p>
The characters will act as bots without any master - usually they attack everything they see, gather some trade materials and even check some objects.
</p>
<p>
You (a real player) can open a who window, browse for characters available, pick some and invite them to your party. If your level and gear is high enough they will accept the invitation and be your bots until you disband the party (the party will persist through logout and server restart for convenience). Some restrictions are introduced for hacking reasons (e.g. you cannot get any item from random bot without giving them some gold)
</p>
<p>
On R2 branch the random bots will even join the Dungeon Finder (needs to be enabled separately using <i>AiPlayerbot.RandomBotJoinLfg = 1</i> config parameter).
</p>
<p>
After some time (about a week by default, configurable) the sub-set will be changed so other bots will be available. At any change the bots will be incrementally randomized emulating level/gear gain.
</p>
<p>
Please note that by default about 20-40 characters will be used as random bots so you need a relatively powerful server to run them (bot AI benefit from multi-threading so multicore CPU is recommended). If your server performance is low you can reduce the number of bots (or disable gathering/grinding) using the configuration parameters.
</p>

<p>
<a href="https://github.com/LordPsyan/LordPsyanBots/wiki/">Back</a>
</p>