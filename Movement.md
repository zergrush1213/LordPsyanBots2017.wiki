<h2>Movement</h2>

<p>
By default your bots will stay in place until you command them to do some other thing.
</p>

<p>
The following strategies can be used to control bot movement:
<br/>
<i>stay</i> - stay in place (default)
<br/>
<i>follow</i> - follow master - including teleporting to instances and taking taxi nodes (flight masters)
<br/>
<i>passive</i> - don't attack, loot, etc. Usually combined with follow to make bots flee with you from some danger. Without this strategy they will try to attack something and will eventually die.
</p>

<p>
While the bot is somewhere far away from the master it needs to be teleported. If there is a meeting stone nearby, select the bot and right-click the stone. When the summoning portal is open, select the bot you want to teleport, then right-click the portal. Bot will be summoned soon. NOTE: there is no need of another player to summon bots.
</p>

<p>
Although controlling strategies is very powerful technique it is not very easy. So there are predefined shortcut commands for adding/removing such strategies:
<ul>
	<li><i>stay</i> - stay in place
	<li><i>follow</i> - follow master
	<li><i>flee</i> - flee with master (do not attack anything)
	<li><i>grind</i> - start grinding
	<li><i>runaway</i> - flee from current target (kite)
</ul>
</p>

<p>
These shortcuts mean adding one strategies and removing others such as:
</p>

<p>To make bots flee with you from the danger:</p>
<pre>
/g reset
/g nc -stay,+follow,+passive
/g co +passive
/g do follow
</pre>


<p>To make bots follow you and assist you in attack:</p>
<pre>
/g nc -stay,+follow,-passive
/g co -passive
/g do follow
</pre>

<p>To make bots stay in place and assist you in attack:</p>
<pre>
/g nc -follow,+stay,+passive
/g co +passive
/g do stay
</pre>

<p>
<b>HINT</b>: you can create several macros and bind them to action bar or keys:
</p>

<p>
<a href="https://github.com/LordPsyan/LordPsyanBots/wiki/">Back</a>
</p>