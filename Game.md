```kotlin
class RoomIdName {
     id: String,
     name: String,
}
class MemberInfo {
     account: String,
     character: String,
     status: String,
}
class Protocol {
     roomId: String,
     name: String,
     type: String,
     rooms: List<RoomIdName>,
     membersInfo: List<MemberInfo>,
     killWho: String,
     beatWho: String,
     from: String,
     msg: String,
     isPublic: Boolean
}
```

## RequestStartGame
* send
```javascript
socket.emit('Game', JSON.stringify({"type": "CreateRoom", "name": "Room 123", "isPublic": true}), function (acknowledgement) { ... });
```
* listen
```javascript
socket.on('Game', function (msg: ProtocolMsg) {
    ...
});
```

## RequestSwitchDay
* send
```javascript
socket.emit('Game', JSON.stringify({"roomId":"RFCVG-FGBJM-VGHBJM-SRTGBI", "type": "RequestSwitchDay"}), function (acknowledgement) { ... });
```
* listen
```javascript
socket.on('Game', function (msg: ProtocolMsg) {
    ...
});
```

## RequestSwitchNight
* send
```javascript
socket.emit('Game', JSON.stringify({"roomId":"RFCVG-FGBJM-VGHBJM-SRTGBI", "type": "RequestSwitchNight"}), function (acknowledgement) { ... });
```
* listen
```javascript
socket.on('Game', function (msg: ProtocolMsg) {
    ...
});
```

## RequestKill
* send
```javascript
socket.emit('Game', JSON.stringify({"roomId":"RFCVG-FGBJM-VGHBJM-SRTGBI", "type": "RequestKill", "killWho": "Vincent"}), function (acknowledgement) { ... });
```
* listen
```javascript
socket.on('Game', function (msg: ProtocolMsg) {
    ...
});
```

## RequestBeat
* send
```javascript
socket.emit('Game', JSON.stringify({"roomId":"RFCVG-FGBJM-VGHBJM-SRTGBI", "type": "RequestBeat", "beatWho": "Vincent"}), function (acknowledgement) { ... });
```
* listen
```javascript
socket.on('Game', function (msg: ProtocolMsg) {
    ...
});
```