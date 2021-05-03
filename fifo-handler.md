<a name="ServerFifoManager"></a>

## ServerFifoManager
FIFO handler for Factorio servers

**Kind**: global class  

* [ServerFifoManager](#ServerFifoManager)
    * [.checkDevServer(newPresence)](#ServerFifoManager+checkDevServer)
    * [.sendToServer(message, [sendWithUsername])](#ServerFifoManager+sendToServer)
    * [.sendToAll(message, [sendWithUsername])](#ServerFifoManager+sendToAll)

<a name="ServerFifoManager+checkDevServer"></a>

### serverFifoManager.checkDevServer(newPresence)
Check if the logging for the development server should be turned off. The presence given already needs to be checked for the correct user ID

**Kind**: instance method of [<code>ServerFifoManager</code>](#ServerFifoManager)  

| Param | Type |
| --- | --- |
| newPresence | <code>Presence</code> | 

<a name="ServerFifoManager+sendToServer"></a>

### serverFifoManager.sendToServer(message, [sendWithUsername])
Sends a message to a Factorio server which has the same channel ID as the message

**Kind**: instance method of [<code>ServerFifoManager</code>](#ServerFifoManager)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| message | <code>Message</code> |  | Discord message to send to server |
| [sendWithUsername] | <code>boolean</code> | <code>true</code> | Whether to send the message with username or not. |

<a name="ServerFifoManager+sendToAll"></a>

### serverFifoManager.sendToAll(message, [sendWithUsername])
Sends a message to all Factorio servers

**Kind**: instance method of [<code>ServerFifoManager</code>](#ServerFifoManager)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| message | <code>Message</code> |  | Discord message to send to server |
| [sendWithUsername] | <code>boolean</code> | <code>true</code> | Whether to send the message with username or not. |

