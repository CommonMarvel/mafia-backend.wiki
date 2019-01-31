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
* listen
```javascript
socket.on('Broadcast', function (msg) {
    ...
});
```
* send
```javascript
socket.emit('Broadcast', JSON.stringify({"title": "test", "content": "test 123 broadcast"}), function (acknowledgement) { ... });
```

## Private Chat
* listen
```javascript
socket.on('Chat', function (msg) {
    ...
});
```
* send
```javascript
socket.emit('Chat', JSON.stringify({"to": "Vincent", "content": "test 123 to Vincent"}), function (acknowledgement) { ... });
```

## Room Chat
* listen
```javascript
socket.on('Room', function (msg) {
    ...
});
```
* send
```javascript
socket.emit('Game', JSON.stringify({"roomId": roomId, "name": "RoomChat", "content": "I'm Human"}), function (acknowledgement) { ... });
```

## Woo Chat
* listen
```javascript
socket.on('Woo', function (msg) {
    ...
});
```
* send
```javascript
socket.emit('Game', JSON.stringify({"roomId": roomId, "name": "WooChat", "content": "I'm werewolf"}), function (acknowledgement) { ... });
```