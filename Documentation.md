#### JSON Declaration:   

***
Login request from client to server and server response:
```json
{
   "type":"login",
   "username":"username"
}
```
```json
{
   "type":"loginResponse",
   "loginSuccessful":true
}
```
Client uploading his message to the server:
```json
{
   "type":"uploadMessage",
   "sender":"username",
   "message":"Wat up?"
}
```
Server distributing message from client to all other clients:
```json
{
   "type":"distributeMessage",
   "sender":"username",
   "message":"Wat up?"
}
```

***

Note: This is the bare minimum amount of communication to make it work right know, for later a more sophisticated communication can be defined.