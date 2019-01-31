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

## Init
```javascript
var socket = io.connect('http://localhost:9092');
```

## Bind
* send
```javascript
socket.emit('Bind', JSON.stringify({"account": "Vincent"}), function (acknowledgement) { ... });
```

## Broadcast Chat
* send
```javascript
socket.emit('Broadcast', JSON.stringify({"title": "test", "content": "test 123 broadcast"}), function (acknowledgement) { ... });
```
* listen
```javascript
socket.on('Broadcast', function (msg: BroadcastMsg) {
    ...
});
```

## Private Chat
* send
```javascript
socket.emit('Chat', JSON.stringify({"to": "Vincent", "content": "test 123 to Vincent"}), function (acknowledgement) { ... });
```
* listen
```javascript
socket.on('Chat', function (msg: ChatMsg) {
    ...
});
```

## Room Chat
* send
```javascript
socket.emit('Game', JSON.stringify({"roomId": roomId, "name": "RoomChat", "content": "I'm Human"}), function (acknowledgement) { ... });
```
* listen
```javascript
socket.on('Room', function (msg: ProtocolMsg)) {
    ...
});
```

## Woo Chat
* send
```javascript
socket.emit('Game', JSON.stringify({"roomId": roomId, "name": "WooChat", "content": "I'm werewolf"}), function (acknowledgement) { ... });
```
* listen
```javascript
socket.on('Woo', function (msg: ProtocolMsg) {
    ...
});
```