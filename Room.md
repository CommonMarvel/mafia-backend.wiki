```kotlin
class BroadcastMsg {
     title: String,
     content: String,
}
class ChatMsg {
     from: String,
     to: String,
     content: String,
}
class ProtocolMsg {
     from: String,
     to: String,
     content: String,
}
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

## Create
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

## List
* send
```javascript
socket.emit('Game', JSON.stringify({"type": "ListRooms"}), function (acknowledgement) { ... });
```
* listen
```javascript
socket.on('Game', function (msg: ProtocolMsg) {
    ...
});
```

## Join
* send
```javascript
socket.emit('Game', JSON.stringify({"roomId":"RFCVG-FGBJM-VGHBJM-SRTGBI", "type": "Join"}), function (acknowledgement) { ... });
```
* listen
```javascript
socket.on('Game', function (msg: ProtocolMsg) {
    ...
});
```

## Leave
* send
```javascript
socket.emit('Game', JSON.stringify({"roomId":"RFCVG-FGBJM-VGHBJM-SRTGBI", "type": "LeaveRoom"}), function (acknowledgement) { ... });
```
* listen
```javascript
socket.on('Game', function (msg: ProtocolMsg) {
    ...
});
```