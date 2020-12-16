# nosql 모델링

```javascript
// workspace
{
    "_id": ObjectId("workspace1"),
    "name": "name",
    "createAt": "2020-11-23 23:59:15",
    "creator": ObjectId("userId1"),
    "profileUrl": "profileUrl"
}
```

```javascript
// user
{
    "_id": ObjectId("user1"),
    "OAuthId": "",
    "fullName": "fullName",
    "isDeleted": false,
}
```

```javascript
// workspaceUserInfo
{
    "_id": ObjectId("workspaceUserInfoId"),
    "title": "title",
    "fullName": "fullName",
    "displayName": "displayName",
    "pause": Date,
    "phoneNumber": "phoneNumber",
    "timeZone": "timeZone",
    "profileUrl": "profileUrl",
    "status": "status",
    "expireStatus": "expireStatus",
    "isAdmin": false,
    "isActive": true,
    "userId": ObjectId("userId1"),
    "workSpace": ObjectId("workspace1")
```

```javascript
//channelConfig
{
    "_id": ObjectId("channelConfigId"),
    "workspaceUserInfoId": ObjectId("workspaceUserInfoId"),
    "channelId":ObjectId("channelId1"),
    "readChatId": 42,
    "isMute": false,
    "notification": 0, // 세가지 상태
    "sectionId": ObjectId("sectionId")
},
```

```javascript
// follows
{
    "_id": ObjectId("followsId"),
    "workspaceUserInfoId": ObjectId("workspaceUserInfoId"),
    "chatId": ObjectId("chatId1")
}
```

```javascript
// section
{
    "_id": ObjectId("sectionId"),
    "name": "sectionName",
    "workspaceUserInfoId": ObjectId("workspaceUserInfoId"),
}
```

```javascript
// channel
{
    "_id": ObjectId("channelId1"),
    "title": "title",
    "description": "description",
    "creator": ObjectId("workspaceUserInfo1"),
    "topic": "topic",
    "createAt": Date,
    "channelType": 0, // public, private, DM
    "isDelete": false
}
```

```javascript
// chat
{
    "_id": ObjectId("chatId1"),
    "pinned": true,
    "createdAt": Date,
    "editedAt": Date,
    "contents": "contents",
    "channel": ObjectId("channelId1"),
    "creator": ObjectId("workspaceUserInfo1"),
    "parentId": ObjectId("chatId1") || null,
    "isDelete": false
}
```

```javascript
// file
{
    "_id": ObjectId("fileId1"),
    "path": "path",
    "fileType": "fileType",
    "name": "name",
    "createAt": Date,
    "creator": ObjectId("workspaceUserInfo1")
}
```

```javascript
// reaction
{
    "_id": ObjectId("reactionId1"),
    "emoticon": ":happy",
    "user": ObjectId("workspaceUserInfo1"),
    "chatId": ObjectId("chatId1")
}
```

```javascript
// userHistory
{
    "_id": ObjectId("userHistoryId1"),
    "userId": ObjectId("userId"),
    "workspaceId" : ObjectId("workspaceId"),
    "path": ObjectId("channelId1"),
    "createAt": Date
}
```