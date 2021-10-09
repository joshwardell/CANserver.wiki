# Firmware v2 Manual

[Manual Root](https://github.com/joshwardell/CANserver/wiki/CANServerManual)

## WebSocket Support

As of firmware version 2.1 the CANServer supports clients subscribing to Analysis Items and Lua Variables.

The websocket endpoint is: http://canserver.local/ws

The CANServer will send a PING frame every 3 seconds.  Clients are required to respond with a PONG frame or the connection will be closed by the CANServer.  Clients can send PING frames and the CANServer will respond with PONG frames but this does not negate the need to respond to the CANServer's PINGs.

The CANServer uses a simple subscribe/publish protocol.
All frames passed back and forth are of the TEXT type, with json payloads

Clients can subscribe (and unsubscribe) to both Analysis Items and Lua Variables.  When any of the subscribed items is updated the CANServer will send the changed value to all subscribed clients.

Subscribed values will be sent at a maximum rate of 25Hz.

The subscription payload (for Analysis Items) is as follows:
```
{
    "t": "sub",
    "p": {
        "i": "<AnalysisItemName>"
    }
}
```
To unsubscribe from the same Analysis Item the json payload is as follows:
```
{
    "t": "unsub",
    "p": {
        "i": "<AnalysisItemName>"
    }
}
```

Lua Variables are handled in the same way (but with a slight differentiation in the json payload):

Subscribe
```
{
    "t": "sub",
    "p": {
        "l": "<LuaVariableName>"
    }
}
```
Unsubscribe
```
{
    "t": "unsub",
    "p": {
        "l": "<LuaVariableName>"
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

