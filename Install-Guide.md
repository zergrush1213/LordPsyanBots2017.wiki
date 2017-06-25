<h2>Install Guide</h2>

<p>
Installing LordPsyanBots can be tricky but easy if you are familiar with the original cores. This guide is for the master branch, but instructions work for the patches branch as well. This is assuming a fresh install of core and databases. If you are trying to add bots to an existing realm, I recommend using the <a href="https://bitbucket.org/lordpsyan/trinitycore-patches/" target="_new">patch.
</p>

<p>
1. Checkout the code from the appropriate branch. There is no core changes, so build and install it using instructions provided by <a href="http://www.trinitycore.info/" target="_new">TrinityCore Wiki</a>.
</p>

<p>
2. Configure AhBot and LordPsyanBots by putting ahbot.conf and aiplayerbot.conf in the same directory where worldserver.exe (in Windows) is located or in bin folder (Linux) ). Feel free to change any value although the default ones are fine. If you wish to enable AhBot, you must modify worldserver.conf to make it work. Be sure to set <i>AuctionHouseBot.Use.Plugins </i> to 1.
</p>

<p>
3. Apply sql/base/character_database.sql to the characters database and unzip and import sql/base/world_database_R{xx}.sql to your world database. the {xx} represents the current revision number.
</p>

<p>
4. This is not required but recommended. Add "Logger.playerbot=3,Console Server" and "Logger.ahbot=3,Console Server" to worldserver.conf.
</p>

<p>
5. Run the server. The first run can be slow as a number of random characters will be created. It is recommended to init them all at once by running "rndbot init" console command.
</p>

<p>
<a href="https://github.com/LordPsyan/LordPsyanBots/wiki/">Back</a>
</p>