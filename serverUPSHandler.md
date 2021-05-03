## Classes

<dl>
<dt><a href="#_UPSHandler">_UPSHandler</a></dt>
<dd><p>UPS handler, generates data that can be fetched. Doesn&#39;t historically store it</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#UPS">UPS</a> : <code>Object</code></dt>
<dd></dd>
</dl>

<a name="_UPSHandler"></a>

## \_UPSHandler
UPS handler, generates data that can be fetched. Doesn't historically store it

**Kind**: global class  

* [_UPSHandler](#_UPSHandler)
    * [new _UPSHandler(servers)](#new__UPSHandler_new)
    * [.exportData()](#_UPSHandler+exportData) ⇒ [<code>Array.&lt;UPS&gt;</code>](#UPS)

<a name="new__UPSHandler_new"></a>

### new \_UPSHandler(servers)

| Param | Type | Description |
| --- | --- | --- |
| servers | <code>Array.&lt;Object&gt;</code> | Array of servers from servers.js |

<a name="_UPSHandler+exportData"></a>

### _UPSHandler.exportData() ⇒ [<code>Array.&lt;UPS&gt;</code>](#UPS)
Get current data for handling

**Kind**: instance method of [<code>\_UPSHandler</code>](#_UPSHandler)  
**Returns**: [<code>Array.&lt;UPS&gt;</code>](#UPS) - - Collected data  
<a name="UPS"></a>

## UPS : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| discordid | <code>discord.Snowflake</code> | Server's Discord channel ID |
| discordname | <code>String</code> | Server's Discord channel name |
| ups | <code>Number</code> | Server's last measured UPS |
| previousTick | <code>Number</code> | Server's last measured gametick |
| playercount | <code>Number</code> | Number of players on the server |

