**メッセージなどのイベントを受け取るにはbot consoleでそれぞれの権限が必要になります**
**また、botがそのチャンネルに参加していないとイベントは受け取れません**

# robot.(hear|respond|topic|catchAll)

```js
robot.hear(/regexp/, res => {});
```

## `robot.hear`
チャンネルやダイレクトメッセージのメッセージを受信します
### `res.message`
```jsonc
{
  "eventTime": /* BotConsoleのイベントリファレンスと同様 */,
  "message": /* BotConsoleのイベントリファレンスと同様 */,
  "embedded": /* BotConsoleのイベントリファレンスと同様 */,
  "createdAt": /* BotConsoleのイベントリファレンスと同様 */,
  "updatedAt": /* BotConsoleのイベントリファレンスと同様 */
}
```
`res.text`は`!{}`などが入っていない文字列になっていたり、`res.rawText`は`!{}`が入っている文字列になっていたりするので、上記のプロパティを利用することを推奨します

**注意** `message`をとるときは`res.message`ではなく、`res.message.message`のように重複する  
(`eventTime`などは`res.message.eventTime`)

## `robot.respond`
チャンネルやダイレクトメッセージのリプライを受信します(`@botName`が冒頭についているメッセージ)  
hubotの仕様で正規表現で`^`は使用できません
### `res.message`
`robot.hear`と同様

## `robot.topic`
トピックの変更を受信します
### `res.message`
```jsonc
{
  "eventTime": /* BotConsoleのイベントリファレンスと同様 */,
  "channel": /* BotConsoleのイベントリファレンスと同様 */,
  "topic": /* BotConsoleのイベントリファレンスと同様 */,
  "updater": /* BotConsoleのイベントリファレンスと同様 */
}
```

## `robot.catchAll`
チャンネルの作成、ユーザーの作成などを受信します
### `res.message`
#### チャンネル作成時
```jsonc
{
  "type": "ChannelCreated",
  "eventTime": /* BotConsoleのイベントリファレンスと同様 */,
  "channel": /* BotConsoleのイベントリファレンスと同様 */
}
```
#### ユーザー作成時
```jsonc
{
  "type": "UserCreated",
  "eventTime": /* BotConsoleのイベントリファレンスと同様 */,
  "userData": /* BotConsoleのイベントリファレンスのuserと同様 */
}
```
`res.user`を参照すると`room: {type: none}`が含まれています  

#### スタンプ作成時
```jsonc
{
  "type": "StampCreated",
  "eventTime": /* BotConsoleのイベントリファレンスと同様 */,
  "id": /* BotConsoleのイベントリファレンスと同様 */,
  "name": /* BotConsoleのイベントリファレンスと同様 */,
  "fileId": /* BotConsoleのイベントリファレンスと同様 */,
  "creator": /* BotConsoleのイベントリファレンスと同様 */
}
```
`res.user`を参照すると`room: {type: none}`が含まれています  

#### BOTにタグが追加された時
```jsonc
{
  "type": "TagAdded",
  "eventTime": /* BotConsoleのイベントリファレンスと同様 */,
  "tagId": /* BotConsoleのイベントリファレンスと同様 */,
  "tag": /* BotConsoleのイベントリファレンスと同様 */
}
```
`res.user`を参照するとダミーユーザーが含まれています  

#### BOTにタグが削除された時
```jsonc
{
  "type": "TagRemoved",
  "eventTime": /* BotConsoleのイベントリファレンスと同様 */,
  "tagId": /* BotConsoleのイベントリファレンスと同様 */,
  "tag": /* BotConsoleのイベントリファレンスと同様 */
}
```
`res.user`を参照するとダミーユーザーが含まれています  

#### BOTがチャンネルに参加した時
```jsonc
{
  "type": "Joined",
  "eventTime": /* BotConsoleのイベントリファレンスと同様 */,
  "channel": /* BotConsoleのイベントリファレンスと同様 */
}
```
`res.user`を参照するとダミーユーザーが含まれています  

#### BOTがチャンネルから退出した時
```jsonc
{
  "type": "Left",
  "eventTime": /* BotConsoleのイベントリファレンスと同様 */,
  "channel": /* BotConsoleのイベントリファレンスと同様 */
}
```
`res.user`を参照するとダミーユーザーが含まれています  

#### BOTが投稿したメッセージに押されているスタンプが変化した時
```jsonc
{
  "type": "BotMessageStampsUpdated",
  "messageId": /* BotConsoleのイベントリファレンスと同様 */,
  "stamps": /* BotConsoleのイベントリファレンスと同様 + α */
}
```
`stamps`はイベントリファレンスの情報に加えて、それぞれの要素に`stampName`というスタンプ名が入っているフィールドが追加されています  

`res.user`を参照するとダミーユーザーが含まれています  

# コールバック関数の引数
```js
robot.hear(/regexp/, res => {
  /* ここで使えるもの */
});
```

## `robot.send(data, ...message)` `res.send(...message)`
`res.send(...message)`の場合、メッセージを受け取ったチャンネルで返信します  
`robot.send(data, ...message)`の場合は`data`で送信先を指定できます  

### `data`
`{ channelID: "channelID" }`または`{ userID: "userID" }`と指定できます  
`userID`の場合はダイレクトメッセージになります  

### `message`
`message`に文字列を入れた場合は、そのメッセージを送信します  
`{type: "stamp", name: "stamp_name"}`のように入れた場合は、受け取ったメッセージにスタンプをつけます 
`stamp_name`に別名は利用できません(traQ内でスタンプをホバーしたときに出る文字列が利用できます)   
一つ呼び出しに含まれるスタンプの送信順番は保障されます(詳しくは例を見てください)  

### 例
```js
robot.hear(/^ping$/, res => {
  res.send(
    "pong", {
      type: "stamp",
      name: "thumbsup"
    }, {
      type: "stamp",
      name: "naruhodo",
      count: 3
    },
    "popong"
  );
});
```
この場合、`ping`と受け取ったときにその`ping`メッセージに`thumbsup`スタンプ、`naruhodo`スタンプ(3つ)を順番におします    
さらにそのチャンネルに
```
ping
popong
```
とメッセージを送信します  

```js
robot.hear(/^foo$/, res => {
  res.send(
    {
      type: "stamp",
      name: "thumbsup"
    }
  );
  res.send(
    {
      type: "stamp",
      name: "naruhodo"
    }
  );
});
```
こうした場合は`thumbsup`スタンプと`naruhodo`スタンプの順番は保障されません  
ちなみに`res.send()`は`Promise`を返さないので`then`や`await`はできません  

## `robot.reply(data, ...message)` `res.reply(...message)`
`robot.send(data, ...message)` `res.send(...message)`と同様ですが、  
送信メッセージの前に受信したメッセージの送信者へのメンションをつけます  
(`@user`から来た場合は`@user hoge`のように)  
### 例
```js
robot.hear(/^hoge$/, res => {
  robot.reply({ userID: res.user.id }, "fuga");
});
```
この場合、`hoge`と受け取ったときにその`hoge`メッセージの送信者のダイレクトメッセージに`@[senderName] fuga`と送信します

## `robot.topic(data, ...message)` `res.topic(...message)`
チャンネルのトピックを変更します
### 例
```js
robot.respond(/^topic\s(.+)$/, res => {
  res.topic(res.match[1], "hogera");
});
```
この場合、`topic topic-name`と受け取ったときそのチャンネルのトピックを
```
topic-name
hogera
```
に変更します

# WebSocketにおけるコマンドの送信
WebSocketモードではコマンドが送信できます  
参考: https://apis.trap.jp/#/bot/connectBotWS

## `rtcstate`コマンド

### 例1
```js
robot.emit('send-rtcstate', {
  channelId: 'CHANNEL_ID',
  states: {
    SESSION_ID1: 'STATE1',
    SESSION_ID2: 'STATE2'
  }
})
```
`rtcstate:CHANNEL_ID:STATE1:SESSION_ID1:STATE2:SESSION_ID2`が送信されます

### 例2
```js
robot.emit('send-rtcstate', null)
```
`rtcstate:null`が送信されます
