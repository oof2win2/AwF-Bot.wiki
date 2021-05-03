## Classes

<dl>
<dt><a href="#rconInterface">rconInterface</a></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#RCONOutput">RCONOutput</a> : <code>Object</code></dt>
<dd></dd>
</dl>

<a name="rconInterface"></a>

## rconInterface
**Kind**: global class  

* [rconInterface](#rconInterface)
    * [new rconInterface(rconConfig, pw)](#new_rconInterface_new)
    * [.rconCommand(command, serverIdentifier)](#rconInterface+rconCommand) ⇒ [<code>Promise.&lt;RCONOutput&gt;</code>](#RCONOutput)
    * [.rconCommandAll(command)](#rconInterface+rconCommandAll) ⇒ <code>Promise.&lt;Array.&lt;RCONOutput&gt;&gt;</code>
    * [.rconCommandAllExclude(command, exclusionServerIdentifiers)](#rconInterface+rconCommandAllExclude) ⇒ <code>Promise.&lt;Array.&lt;RCONOutput&gt;&gt;</code>

<a name="new_rconInterface_new"></a>

### new rconInterface(rconConfig, pw)
RCON interface for servers


| Param | Type | Description |
| --- | --- | --- |
| rconConfig | <code>Array.&lt;Object&gt;</code> | Array of RCON configs |
| rconConfig.rconport | <code>number</code> | Port of RCON |
| rconConfig.server | <code>Object</code> | Server object from [../servers.js](../servers.js) |
| pw | <code>string</code> | RCON password - Same for all servers |

<a name="rconInterface+rconCommand"></a>

### rconInterface.rconCommand(command, serverIdentifier) ⇒ [<code>Promise.&lt;RCONOutput&gt;</code>](#RCONOutput)
Send a RCON command to a Factorio server

**Kind**: instance method of [<code>rconInterface</code>](#rconInterface)  
**Returns**: [<code>Promise.&lt;RCONOutput&gt;</code>](#RCONOutput) - RCON output or error. Can be "Server couldn't be found" if no server was found  

| Param | Type | Description |
| --- | --- | --- |
| command | <code>string</code> | Command to send to the server. Automatically prefixed with / |
| serverIdentifier | <code>discord.Snowflake</code> \| <code>String</code> | Identifier for server. Either server's Discord channel ID, Discord name or debug name |

<a name="rconInterface+rconCommandAll"></a>

### rconInterface.rconCommandAll(command) ⇒ <code>Promise.&lt;Array.&lt;RCONOutput&gt;&gt;</code>
Send a RCON command to all Factorio servers

**Kind**: instance method of [<code>rconInterface</code>](#rconInterface)  
**Returns**: <code>Promise.&lt;Array.&lt;RCONOutput&gt;&gt;</code> - RCON output of all servers  

| Param | Type | Description |
| --- | --- | --- |
| command | <code>string</code> | Command to send to the servers. Automatically prefixed with / |

<a name="rconInterface+rconCommandAllExclude"></a>

### rconInterface.rconCommandAllExclude(command, exclusionServerIdentifiers) ⇒ <code>Promise.&lt;Array.&lt;RCONOutput&gt;&gt;</code>
Send a RCON command to all Factorio servers except the one you specify

**Kind**: instance method of [<code>rconInterface</code>](#rconInterface)  
**Returns**: <code>Promise.&lt;Array.&lt;RCONOutput&gt;&gt;</code> - RCON output of servers  

| Param | Type | Description |
| --- | --- | --- |
| command | <code>string</code> | Command to send to the servers. Automatically prefixed with / |
| exclusionServerIdentifiers | <code>Array.&lt;discord.Snowflake&gt;</code> \| <code>Array.&lt;String&gt;</code> | Identifier of server to exclude |

<a name="RCONOutput"></a>

## RCONOutput : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| resp | <code>String</code> \| <code>Error</code> | RCON output or error |
| server | <code>Object</code> | Server |

