## Functions

<dl>
<dt><a href="#bubbleSort">bubbleSort(arr)</a> ⇒ <code>Array</code></dt>
<dd><p>Sorts an array with BubbleSort. Tested with strings and numbers.</p>
</dd>
<dt><a href="#getServerFromChannelInput">getServerFromChannelInput(channelID)</a> ⇒ <code>object</code> | <code>null</code></dt>
<dd></dd>
<dt><a href="#runShellCommand">runShellCommand(cmd)</a> ⇒ <code>childprocess.stdout</code> | <code>childprocess.stderr</code></dt>
<dd><p>Run a shell command. Returns only after the command is finished. DOesn&#39;t allow for extra specifications</p>
</dd>
<dt><a href="#sortModifiedDate">sortModifiedDate(pathArr)</a> ⇒ <code>Array.&lt;Object&gt;</code></dt>
<dd><p>Sort a directory&#39;s contents by date modified</p>
</dd>
<dt><a href="#createPagedEmbed">createPagedEmbed(fields, embedMsgOptions, options, maxPageCount)</a></dt>
<dd></dd>
<dt><a href="#checkBan">checkBan(playername)</a></dt>
<dd><p>Check whether or not a player is on the banlist</p>
</dd>
<dt><a href="#addban">addban(playername, reason)</a></dt>
<dd><p>Add a player to the banlist</p>
</dd>
<dt><a href="#removeban">removeban(playername)</a></dt>
<dd><p>Remove a player from the banlist</p>
</dd>
</dl>

<a name="bubbleSort"></a>

## bubbleSort(arr) ⇒ <code>Array</code>
Sorts an array with BubbleSort. Tested with strings and numbers.

**Kind**: global function  
**Returns**: <code>Array</code> - Sorted array  

| Param | Type | Description |
| --- | --- | --- |
| arr | <code>Array</code> | Unsorted array |

<a name="getServerFromChannelInput"></a>

## getServerFromChannelInput(channelID) ⇒ <code>object</code> \| <code>null</code>
**Kind**: global function  
**Returns**: <code>object</code> \| <code>null</code> - A server object from the servers.js file  

| Param | Type | Description |
| --- | --- | --- |
| channelID | <code>discord.Snowflake</code> | ID of the Discord channel that you are trying to get |

<a name="runShellCommand"></a>

## runShellCommand(cmd) ⇒ <code>childprocess.stdout</code> \| <code>childprocess.stderr</code>
Run a shell command. Returns only after the command is finished. DOesn't allow for extra specifications

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| cmd | <code>string</code> | Shell command to run |

<a name="sortModifiedDate"></a>

## sortModifiedDate(pathArr) ⇒ <code>Array.&lt;Object&gt;</code>
Sort a directory's contents by date modified

**Kind**: global function  
**Returns**: <code>Array.&lt;Object&gt;</code> - Array of path objects, sorted by last modified. has path and mtime (modified time)  

| Param | Type | Description |
| --- | --- | --- |
| pathArr | <code>Array.&lt;string&gt;</code> | Path to the directory you want to get files from and sort by modified date |

<a name="createPagedEmbed"></a>

## createPagedEmbed(fields, embedMsgOptions, options, maxPageCount)
**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| fields | <code>Array</code> |  |
| embedMsgOptions | <code>object</code> | Standard |
| options | <code>object</code> |  |
| maxPageCount | <code>options.maxPageCount</code> | maximum number of things on the page |

<a name="checkBan"></a>

## checkBan(playername)
Check whether or not a player is on the banlist

**Kind**: global function  

| Param | Type |
| --- | --- |
| playername | <code>String</code> | 

<a name="addban"></a>

## addban(playername, reason)
Add a player to the banlist

**Kind**: global function  

| Param | Type |
| --- | --- |
| playername | <code>String</code> | 
| reason | <code>String</code> | 

<a name="removeban"></a>

## removeban(playername)
Remove a player from the banlist

**Kind**: global function  

| Param | Type |
| --- | --- |
| playername | <code>String</code> | 

