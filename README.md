# ChatHelper 使用文档

文件入口：
- `@/utils/chat.js`

导入方式：

```js
import { ChatHelper } from "@/utils/chat.js";
```

当前聊天公共能力已经拆分到这些文件中：
- `@/utils/chat/constants.js`
- `@/utils/chat/helpers.js`
- `@/utils/chat/conversation.js`
- `@/utils/chat/im.js`
- `@/utils/chat/send.js`
- `@/utils/chat/media.js`
- `@/utils/chat/storage.js`
- `@/utils/chat/content.js`

但页面层仍然只需要使用 `ChatHelper` 即可。

## 1. 常量

```js
ChatHelper.CHAT_MESSAGE_TYPES.TEXT
ChatHelper.CHAT_MESSAGE_TYPES.IMAGE
ChatHelper.CHAT_MESSAGE_TYPES.VIDEO
ChatHelper.CHAT_MESSAGE_TYPES.FILE
ChatHelper.CHAT_MESSAGE_TYPES.RED_PACKET

ChatHelper.CHAT_MEDIA_ROOT
// _doc/chat_media
```

## 2. 用户对象格式

发送和聊天记录里推荐统一用这个结构：

```js
const currentUser = {
  name: "A",
  uid: "A",
  address: "0x1a8fe97AcAe9F5d85b5efCccc04658549ce2e851"
}

const peerUser = {
  name: "B",
  uid: "B",
  address: "0x369202aEE27aC828c961116286303737B02C1544"
}
```

如果你接了真实 IM，`currentUser.uid` 也可以传真实的 IM UID。

## 3. IM 初始化、连接、断开

### 3.1 初始化 IM

只初始化配置，不主动连接：

```js
await ChatHelper.initIM({
  currentUser,
  uid: "d167b98aeae34527917eee3756e9aedb",
  addr: "wss://sns.novashop.cn/wss",
  token: "your-im-token",
  onConnectStatus: (status, reasonCode) => {
    console.log("IM status:", status, "reasonCode:", reasonCode)
  }
})
```

参数说明：
- `currentUser`：当前用户
- `uid`：真实 IM UID
- `addr`：IM websocket 地址
- `token`：IM token
- `onConnectStatus`：连接状态监听

### 3.2 连接 IM

```js
await ChatHelper.connectIM({
  currentUser,
  uid: "d167b98aeae34527917eee3756e9aedb",
  addr: "wss://sns.novashop.cn/wss",
  token: "your-im-token"
})
```

### 3.3 断开 IM

```js
ChatHelper.disconnectIM()
```

## 4. 刷新会话列表

```js
const list = await ChatHelper.refreshConversationList({
  msg_count: 1
})
```

返回值就是会话数组，通常你页面里再自己做一次格式化：

```js
const conversationList = list.map((item) => ({
  channelID: item.channel_id || item.channelID,
  channelType: item.channel_type || item.channelType
}))
```

这个方法底层调用的是：
- `v1/conversation/sync`

## 5. 发送消息

下面几个发送方法都建议传这几个公共参数：

```js
const sendParams = {
  currentUser,
  peerUser,
  token: "your-im-token",
  channelType: 1,
  getConversationList: async () => {
    return await ChatHelper.refreshConversationList({ msg_count: 20 })
  }
}
```

### 5.1 发送文本

```js
const result = await ChatHelper.sendText({
  ...sendParams,
  text: "你好"
})
```

说明：
- 会先调用文本审核接口 `v1/message/text`
- 审核通过后再发送
- 会自动写本地聊天记录
- 会自动镜像一份到对方本地视角，方便 A/B/C/D 测试

### 5.2 发送图片

方式一：让方法内部自己选图

```js
const result = await ChatHelper.sendImage(sendParams)
```

方式二：先自己选图，再传路径

```js
const path = await ChatHelper.pickLocal("image")

const result = await ChatHelper.sendImage({
  ...sendParams,
  path
})
```

说明：
- 会调用上传接口 `https://ims.novashop.cn/v1/file/upload`
- 会把上传后的远程路径写进消息内容
- 会把图片本地保存到 `_doc/chat_media`

### 5.3 发送视频

```js
const result = await ChatHelper.sendVideo(sendParams)
```

或者：

```js
const path = await ChatHelper.pickLocal("video")

const result = await ChatHelper.sendVideo({
  ...sendParams,
  path
})
```

### 5.4 发送文件

```js
const result = await ChatHelper.sendFile(sendParams)
```

或者：

```js
const path = await ChatHelper.pickLocal("file")

const result = await ChatHelper.sendFile({
  ...sendParams,
  path
})
```

### 5.5 发送红包

```js
const result = await ChatHelper.sendRedPacket({
  ...sendParams,
  amount: 1.00,
  blessing: "恭喜发财"
})
```

可选参数：
- `quantity`
- `set`
- `pwd`
- `xj`
- `is_verify`
- `status`

红包底层调用的是：
- `v1/message/send`

### 5.6 通用发送

如果你后面还有自定义消息类型，也可以直接用：

```js
const result = await ChatHelper.sendMessage({
  currentUser,
  peerUser,
  type: ChatHelper.CHAT_MESSAGE_TYPES.TEXT,
  payload: { text: "hello" },
  channelType: 1,
  getConversationList: async () => {
    return await ChatHelper.refreshConversationList({ msg_count: 20 })
  }
})
```

## 6. 选择本地图片、视频、文件

```js
const imagePath = await ChatHelper.pickLocal("image")
const videoPath = await ChatHelper.pickLocal("video")
const filePath = await ChatHelper.pickLocal("file")
```

## 7. 聊天记录

### 7.1 获取本地聊天记录

```js
const list = await ChatHelper.getChatHistory({
  ownerAddr: currentUser.address,
  peerAddr: peerUser.address,
  limit: 50
})
```

说明：
- `ownerAddr` 是当前视角是谁
- `peerAddr` 是正在和谁聊天

例如：
- A 看和 B 的记录：`ownerAddr = A.address`，`peerAddr = B.address`
- B 看和 A 的记录：`ownerAddr = B.address`，`peerAddr = A.address`


### 7.1 获取本地会话列表

```js
const list = await ChatHelper.getLocalConversationList({
  ownerAddr: currentUser.address,
})
```

说明：
- `ownerAddr` 是当前视角是谁
- `peerAddr` 是正在和谁聊天




### 7.2 清空所有聊天记录

```js
await ChatHelper.clearAllChatRecords()
```

## 8. 历史同步

如果已经接上真实 IM，可以调用：

```js
const list = await ChatHelper.syncHistory({
  peerUser,
  limit: 50
})
```

## 9. 实时监听消息

```js
ChatHelper.addMessageListener((plain, raw) => {
  console.log("plain", plain)
  console.log("raw", raw)
})
```

## 10. 图片、视频、文件保存到本地

### 10.1 只保存，不打开

```js
const imagePath = await ChatHelper.saveImageToLocal(messageItem)
const videoPath = await ChatHelper.saveVideoToLocal(messageItem)
const filePath = await ChatHelper.saveFileToLocal(messageItem)
```

### 10.2 图片预览时自动保存

```js
await ChatHelper.previewImageMessage(messageItem)
```

效果：
- 如果图片还是远程地址，会先下载
- 下载后保存到 `_doc/chat_media`
- 再自动调用图片预览

### 10.3 视频保存到本地

```js
const videoPath = await ChatHelper.saveVideoMessage(messageItem)
```

### 10.4 文件打开前自动保存

```js
const filePath = await ChatHelper.openFileMessage(messageItem)
```

效果：
- 如果文件还是远程地址，会先下载
- 保存到本地
- 再调用 `uni.openDocument`

## 11. 如何判断媒体是不是已经保存到本地

```js
const ok = ChatHelper.isPersistentPath(path)
```

返回 `true` 说明路径已经是：

```js
_doc/chat_media/...
```

## 12. 如何拿到媒体真实展示路径

```js
const url = ChatHelper.resolveMediaUrl(path)
```

适用场景：
- 数据库存的是相对路径
- 页面展示时需要自动补 CDN 前缀

## 13. 返回结果说明

大多数发送方法返回结构类似：

```js
{
  message,
  plain
}
```

红包返回结构类似：

```js
{
  result,
  plain,
  localPayload
}
```

常用字段：
- `plain.msg_id`
- `plain.content`
- `plain.msg_type`
- `plain.owner_addr`
- `plain.peer_addr`

## 14. 页面里常用接法

### 14.1 连接 IM

```js
await ChatHelper.connectIM({
  currentUser: {
    ...this.sendUser,
    uid: this.imUid
  },
  uid: this.imUid,
  addr: this.wsAddr,
  token: this.imToken
})
```

### 14.2 刷新会话

```js
const list = await ChatHelper.refreshConversationList({
  msg_count: 1
})
```

### 14.3 发送文本

```js
const result = await ChatHelper.sendText({
  currentUser,
  peerUser,
  token: this.imToken,
  channelType: 1,
  text: this.messageText,
  getConversationList: async () => {
    return await ChatHelper.refreshConversationList({ msg_count: 20 })
  }
})
```

### 14.4 点击图片自动保存并预览

```js
await ChatHelper.previewImageMessage(item)
```

### 14.5 点击文件自动保存并打开

```js
await ChatHelper.openFileMessage(item)
```

## 15. A/B/C/D 本地测试逻辑

这套测试页做的是“双视角本地镜像”：

1. A 发给 B
2. A 本地会写一条“我发的”
3. B 本地也会镜像一条“我收的”
4. 切到 B 视角，再查 `ownerAddr = B.address`、`peerAddr = A.address` 的记录，就能看到

所以单机测试时不用真的拿两台手机，也能先跑收发视角。

## 16. 注意点

- 上传接口是：`https://ims.novashop.cn/v1/file/upload`
- 图片/视频/文件展示访问会走 CDN：`https://imcdn.007bot.cn/`
- 本地保存目录是：`_doc/chat_media`
- 现在测试页里还有一部分旧重复方法保留着，但后面的新方法已经覆盖掉了，功能会优先走新的公共层
