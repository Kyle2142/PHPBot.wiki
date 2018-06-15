## Editing
Lets start with messages to edit:
```php
$text_msg = $bot->sendMessage(123, 'test'); //convenience function exists
$media_msg = $bot->api->sendDocument(['chat_id'=>123, 'document'=>new CURLFile('./example.txt')]); //raw api
```

You can change the text or [inline keyboard](https://core.telegram.org/bots#inline-keyboards-and-on-the-fly-updating) of a message, or the caption of a message with media:
```php
$bot->editMessageText(
    $text_msg->chat->id,            //chat_id
    $text_msg->message_id,          //message_id
    "This is an edited message!");  //text

$bot->api->editMessageCaption([
    'chat_id' => $media_msg->chat->id,
    'message_id' => $media_msg->message_id,
    'caption' => "This media caption has been edited!"
]);
```
## Deleting
If we decide that we want to delete a message, there are a few points to note, taken from the [botAPI](https://core.telegram.org/bots/api#deletemessage):
- A message can only be deleted if it was sent less than **48** hours ago. (this does not apply if the bot is an admin)
- Bots can delete outgoing messages in groups and supergroups.
- Bots granted _can_post_messages_ permissions can delete outgoing messages in channels.
- If the bot is an administrator of a group, it can delete any message there.
- If the bot has the _can_delete_messages_ permission in a supergroup or a channel, it can delete any message there.
Returns `True` on success.
```php
$bot->deleteMessage(12345678, 5); //delete 5th message in the private chat with 12345678

$bot->deleteMessage('@examplechannel', 506); //deletes the 506th message in @examplechannel. 
```
We can use the result of previous messages to delete them:
```php
$bot->deleteMessage($text_msg->chat->id, $text_msg->message_id); //deletes the message we sent and edited before
```