## Broadcast Chat
```javascript
socket.on('Broadcast', function (msg) {
    ...
});
```
```javascript
socket.emit('Broadcast', JSON.stringify({"title": "test", "content": "test 123 broadcast"}));
```

## Room Chat
```javascript
socket.on('Room', function (msg) {
    ...
});
```
```javascript
socket.emit('Game', JSON.stringify({"roomId": roomId, "name": "RoomChat", "content": "I'm Human"}));
```

## Woo Chat
```javascript
socket.on('Woo', function (msg) {
    ...
});
```
```javascript
socket.emit('Game', JSON.stringify({"roomId": roomId, "name": "WooChat", "content": "I'm werewolf"}));
```

## Private Chat
```javascript
socket.on('Chat', function (msg) {
    ...
});
```
```javascript
socket.emit('Chat', JSON.stringify({"to": "Vincent", "content": "test 123 to Vincent"}));
```