# Firmware v2 Manual

[Manual Root](https://github.com/joshwardell/CANserver/wiki/CANServerManual)

## WebSocket Support

As of firmware version 2.1 the CANServer supports clients subscribing to Analysis Items and Lua Variables.

The websocket endpoint is: **ws://canserver.local/ws** (Depending on what you have set the hostname to. Will always be &lt;hostname&gt;.local.  See [Network](https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Network) for details on that).

The CANServer will send a PING frame every 3 seconds.  Clients are required to respond with a PONG frame or the connection will be closed by the CANServer.  Clients can send PING frames and the CANServer will respond with PONG frames but this does not negate the need to respond to the CANServer's PINGs.

The CANServer uses a simple subscribe/publish protocol.
All frames passed back and forth are of the TEXT type, with json payloads

Clients can subscribe (and unsubscribe) to Analysis Items, Lua Variables, and Display Strings.  When any of the subscribed items are updated the CANServer will send the changed value to all subscribed clients.

Subscribed values will be sent at a maximum rate of 25Hz.

### Analysis Items
- https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Analysis
#### Subscribe payload
```
{
    "t": "sub",
    "p": {
        "i": "<AnalysisItemName>"
    }
}
```
#### Unsubscribe payload
```
{
    "t": "unsub",
    "p": {
        "i": "<AnalysisItemName>"
    }
}
```

### LUA Variables
- https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Scripting#variable-methods
#### Subscribe payload
```
{
    "t": "sub",
    "p": {
        "l": "<LuaVariableName>"
    }
}
```
#### Unsubscribe payload
```
{
    "t": "usub",
    "p": {
        "l": "<LuaVariableName>"
    }
}
```

### Display Strings
- https://github.com/joshwardell/CANserver/wiki/CANServer-v2-Scripting#microdisplay-methods
#### Subscribe payload
```
{
    "t": "sub",
    "p": {
        "d": <DisplayId (0-3)>
    }
}
```
#### Unsubscribe payload
```
{
    "t": "usub",
    "p": {
        "d": <DisplayId (0-3)>
    }
}
```

Once subscriptions have been sent to the server any time a subscribed item or variable is changed it will be sent to the client.  The format of the frame is follows:

(This example is for an Analysis Item)
```
{
    "t": "val",
    "p": {
        "i": "<AnalysisItemName>",
        "v": 8833.23
    }
}
```

(This example is for an Lua Variable)
```
{
    "t": "val",
    "p": {
        "l": "<LuaVaraibleName>",
        "v": 8833.23
    }
}
```

