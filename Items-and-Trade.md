<h2>Items and Trading</h2>

<p>
Items are the essential part of the game, so LordPsyanBots offer you some functionality to interact with the bot about getting the information and trading the items. <b>Note</b>: bot will respond and trade only with his master for security reason.
</p>
<p>
If you open a trade window the bot will tell how many of which item it currently has. The items will be told as links so you can use this in your further conversation. You can place some your items and gold to the trade window and the bot will accept the trade and get the items and gold you trade. When you need the bot to place and item to the trade, just whisper item link to them (you can pick the link from the list bot gave you when the trade begins). You can replace item link with item quality word (e.g. gray, green, rare, epic etc. followed by optional item count). If you need gold, whisper a number in format <i>3g7s5c</i> and it will be added to trade. Accept the trade and the items will be yours.
</p>

<p>
To get information about some item several commands are available. The commands usually end with an item link which you can create by shift-clicking the item while cursor is in chat window.

<pre>[item]</pre>
Bot will tell how many of that item he has and how this item is useful for he (i.e. for a quest, including information how many items is still needed)
<br/>

<pre>u [item]</pre>
Bot will use this item. Optional [target] link can be appended to this command making the bot use the item against this target (can be any player, npc, game object, etc.)
<br/>

<pre>e [item]</pre>
Bot will equip this item in the appropriate slot. If the slot is occupied the existing item will go to the backpack and replaced with given one. <i>[item]</i> link can be replaced with equipment set name so bot will activate the specified equipment set
<br/>

<pre>ue [item]</pre>
Bot will un-equip this item from the appropriate slot leaving it empty.
</p>

<pre>destroy [item]</pre>
Bot will destroy this item. This cannot be undone.
</p>

<p>
Although bot is allowed to interact with its master only, it still can trade with any vendor. Just make sure you have the vendor selected, the vendor trade window is open and the bot is in the reach range with the vendor. The commands are:
<pre>s [item]</pre>
Bot will sell this item to the vendor, <i>[item]</i> can be replaced with <i>*</i> so bot will sell all gray (poor quality) items
<br/>

<pre>b [item]</pre>
Bot will buy this item to the vendor
<pre>bank [item]</pre>
Bot will place this item to the bank
<pre>bank -[item]</pre>
Bot will withdraw this item from the bank
<pre>gb [item]</pre>
Bot will place this item to the guild bank
<pre>gb -[item]</pre>
Bot will withdraw this item from the guild bank
</p>
<p>
For banks and vendors the banker or NPC must be within direct contact with the bot.
</p>

<p>
<a href="https://github.com/LordPsyan/LordPsyanBots/wiki/">Back</a>
</p>