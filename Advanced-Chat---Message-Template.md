Inside the index.hmtl you can find a template for messages. If you want to customise your template you can use the following variables inside the template.

| Variable         | Example               | Description                               |
| ---------------- | --------------------- | ----------------------------------------- |
| avatar           | <img src="..."\>      | Userprofile image 300x300                 |
| classes          | msg animate__animated subscriber | Classes used by message wrapper           |
| color            | #B33B19               | Username color                            |
| displayName      | Blackywersonst        | Username that will be displayed in chat   |
| message          | I'm a Message         | Message text                              |
| monthsSubscribed | 57                    | How long the user is subed to the channel |
| msgId            | MessageID             | Message id provided by twitch             |
| role             | 4                     | Role of the user provided by Streamer.bot |
| userId           | 27638012              | User id provided by twitch                |
| time             | 19:36                 | Time when the message was send            |

### Default Template

![Message Example](https://i.imgur.com/lxdTTeF.png)

```html
<template id="message">
    <li id="{{msgId}}" class="{{classes}}">
        <div class="avatar">
            {{avatar}}
        </div>
        <div class="message ">
            <span class="badges">{{badges}}</span>
            <span class="name" style="--userColor:{{color}}">{{displayName}}</span>
            <div class="content">{{message}}</div>
            <div class="time">{{time}}</div>
        </div>
    </li>
  </template>
```
