# ChatChannel API
ChatChannel API是GameCoreAPI的子API之一<br>
它提供了简易的方法来让小游戏插件创建，编辑，移除属于自己的聊天频道

### 创建新的聊天频道
```php
create(string $gameid, string $channelname, array $options = []) : ?int
```
* string $gameid 小游戏id
* string $channelname 聊天频道名
* array $options 聊天频道选项
<br>
Options下，提供了三种可自定义选项

```php
$options = [
 'maxPlayer' => 255 //聊天频道内最多可拥有的人数
 'muteDefault' => false //聊天频道内默认是否禁言
 'chatFormat' => "[PLAYER_NAME]: MESSAGE" //聊天频道内专用的聊天格式
]
```
chatFormat选项提供了聊天频道自定义聊天格式的功能，设置chatFormat选项，可以加入彩色字符或其他符号，来提高聊天栏的视觉效果<br>
例:

```php
GameCoreAPI::getInstance()->getAPI()->getChatChannelAPI()->create('2a1b7y9k', 'test', array('chatFormat' => "§6[§fPLAYER_NAME§6] {MESSAGE}"))
```
在游戏内就会是这样<br>
![chatchannel_example](https://i.loli.net/2020/04/30/VZDc6fgTiXwdRK3.png)