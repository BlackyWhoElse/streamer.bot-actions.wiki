# Preview
![prediction](https://user-images.githubusercontent.com/2930941/177168691-6292de1c-6e30-4e6a-bb19-f135f0ea6ab8.png)

**Top Winners**
![topWinners](https://user-images.githubusercontent.com/2930941/177167655-db1e6eb3-cfc9-440d-9cd9-16e7499ed7e0.png)
The number of top winners can be altered via the settings variable inside the script.js

# How to use
## OBS
- Add index.html to OBS as Browser Source
- Add Show and Hide Transition to your Source

## Streamer.Bot (optional)
These actions are just placeholders and will not add any function out of the box. They are only for convenience so you don't have to create your own. All logic is working independently and these are only for additional actions like playing sound or showing prediction. 
```
TlM0RR+LCAAAAAAABADlVUuL1EAQvgv+h5DzlvS7095EUA8eZEE8iId+VMZgHmMeszss89/tJITJzCxeZIcBIdDp+r56UF9199PrV0mS7rDtiqZO3ybsbjLUtsK4S9N5a30f4S5avo/7JHmalwgVYeRJzzzjJgAyGkB4T8BlwgD1jkollaNCzrEmp98DDmP8eijLoxVr60oc4/XtgCv7oy+HgB/apvpUdH3T7iMlt2W34iwFv7e1xxgk+dJiKKayV3k3bTNsR9q3ImywT+B5mi0f7L67H+rLPK2tQ1O9mz0uUN/UfmhbrPtLbNXDH+fWj2Nd55BvytJuOwwrdAYPd8+rkFvKiUEJzmQMhOMaMmNysC4wSoRhjqnrqNCi7W9chMW2auNE2dly6kpquxC/Y0WrRisTdKa9AOmoB0GUABtbDFJlVCvNjRXuzPEBi83PsSLyhpwi/X475qOEmFNgadSJPn/TaK6wDvg45jlaD8vvSw2eocIaRhlwGqdP5IyDtZyDzrzSlAkuJF5l8D43/teNz91LaYAmw0xpDUIaHq9gZ8CpLAMkWlqhmOPkOof/Hrum3P2vKhAMRDAG8QmMD6GWGgzLc/ACNUfqhNLiKip83Yabv4L/WYRxmZlzJ1eu0a2qYpEL//AH2KEe5uoIAAA=
```
- Make sure that Streamer Bot is running while using it and Websocket Server is running on port 8080
  - If it is not possible to run port 8080 switch the port in script.js

# Customize
You can change the appearance of this widget via the '**Custom CSS**' Field inside the '**Browser Source**'. Just copy and paste this CSS there and make your adjustment.

For an easier time customizing your widget open index.html inside a browser and press F12 to open up the Developer console.

<html><body>
<!--StartFragment--><h3><strong>Settings</strong>
</h3>
<p>A settings object can be found in script.js. This can be used to alter animations and core settings.</p>
<p>Note: If you want to use other animations check <a href="https://animate.style/" rel="nofollow">here</a></p>
<div class="highlight highlight-source-js notranslate position-relative overflow-auto"><pre><span class="pl-k">var</span> <span class="pl-s1">settings</span> <span class="pl-c1">=</span> <span class="pl-kos">{</span>
    <span class="pl-s">"websocketURL"</span>: <span class="pl-s">"ws://localhost:8080/"</span><span class="pl-kos">,</span>
    <span class="pl-s">"debug"</span>: <span class="pl-c1">false</span><span class="pl-kos">,</span>
    <span class="pl-s">"blacklist"</span>: <span class="pl-kos">{</span>
        <span class="pl-s">"user"</span>: <span class="pl-kos">[</span><span class="pl-s">"Nightbot"</span><span class="pl-kos">,</span><span class="pl-kos">]</span><span class="pl-kos">,</span>
        <span class="pl-s">"words"</span>: <span class="pl-kos">[</span><span class="pl-kos">]</span>
    <span class="pl-kos">}</span><span class="pl-kos">,</span>
    <span class="pl-s">"animations"</span>: <span class="pl-kos">{</span>
        <span class="pl-s">"animation"</span>: <span class="pl-c1">true</span><span class="pl-kos">,</span>
        <span class="pl-s">"hidedelay"</span>: <span class="pl-c1">0</span><span class="pl-kos">,</span>
        <span class="pl-s">"hideAnimation"</span>: <span class="pl-s">"fadeOut"</span><span class="pl-kos">,</span>
        <span class="pl-s">"showAnimation"</span>: <span class="pl-s">"bounceInLeft"</span>
    <span class="pl-kos">}</span><span class="pl-kos">,</span>
    <span class="pl-s">"YouTube"</span>: <span class="pl-kos">{</span>
        <span class="pl-s">"defaultChatColor"</span>: <span class="pl-s">"#f20000"</span><span class="pl-kos">,</span>
    <span class="pl-kos">}</span><span class="pl-kos">,</span>
    <span class="pl-s">"Twitch"</span>: <span class="pl-kos">{</span>
        <span class="pl-s">"defaultChatColor"</span>: <span class="pl-s">"#9147ff"</span><span class="pl-kos">,</span>
    <span class="pl-kos">}</span><span class="pl-kos">,</span>
<span class="pl-kos">}</span><span class="pl-kos">;</span></pre></div>


| Variable        | Default                       | Description                                                                                                                |
| --------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| websocketURL    | ws://localhost:8080/          | The url to your streamer.bot instance. If you run streamer bot out of the box on the same pc you dont have to change that. |
| debug           | false                         | This is for styling and debuging only. if true it will endlessly add a message to your chat overlay.                       |
| blacklist user  | ["Nightbot","Jarwiswersonst"] | A list of users who will not be displayed in the chatbox.                                                                  |
| blacklist words | []                            | A list of words who will not be displayed in the chatbox.                                                                  |
| animation       | true                          | Use animations for message.                                                                                                |
| hidedelay       | 0                             | Delay in ms when the message should be hidden. (if 0 the message will stay for ever)                                       |
| hideAnimation   | fadeOut                       | Animation name to hide a message                                                                                           |
| showAnimation   | bounceInLeft                  | Animation name to show a message                                                                                           |

## Settings

A settings object can be found in script.js. This can be used to alter animations and core settings.

Note: If you want to use other animations check [here](https://animate.style/)

```js
var settings = {
    "websocketURL": "ws://localhost:8080/",
    "debug": false,
    "blacklist": {
        "user": ["Nightbot",],
        "words": []
    },
    "animations": {
        "animation": true,
        "hidedelay": 0,
        "hideAnimation": "fadeOut",
        "showAnimation": "bounceInLeft"
    },
    "YouTube": {
        "defaultChatColor": "#f20000",
    },
    "Twitch": {
        "defaultChatColor": "#9147ff",
    },
};

```
| Variable                                     | Default                       | Description                                                                                                                |
| -------------------------------------------- | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| websocketURL                                 | ws://localhost:8080/          | The url to your streamer.bot instance. If you run streamer bot out of the box on the same pc you dont have to change that. |
| debug                                        | false                         | This is for styling and debuging only. if true it will endlessly add a message to your chat overlay.                       |
| blacklist user                               | ["Nightbot","Jarwiswersonst"] | A list of users who will not be displayed in the chatbox.                                                                  |
| blacklist words                              | []                            | A list of words who will not be displayed in the chatbox.                                                                  |
| animation 	true 	Use animations for message. |
| hidedelay                                    | 0                             | Delay in ms when the message should be hidden. (if 0 the message will stay for ever)                                       |
| hideAnimation                                | fadeOut                       | Animation name to hide a message                                                                                           |
| showAnimation                                | bounceInLeft                  | Animation name to show a message                                                                                           |

## CSS

```css

:root {
     /* Top - flex-start  Bottom - flex-end */
    --widget-grow-position:flex-start;
    --background-color: #0e0e10;
    --timer-color: #9146FF;
    --timer-background: #1f1f23;
    --spacer-color: #18181b;
    --outcome-1-color: #4ca3ff;
    --outcome-2-color: #f763ed;
    --outcome-3-color: #f7c863;
    --outcome-4-color: #68f763;
    --outcome-5-color: #f76363;
    --outcome-6-color: #63edf7;
    --outcome-7-color: #8b63f7;
    --outcome-8-color: #f7ed63;
    --outcome-9-color: #6392f7;
    --outcome-10-color: #63f7ad;
    --font-family: 'Roboto', sans-serif;
    --font-size: 16px;
    --title-font-size: 30px;
    --summery-font-size: 20px;
    --outcome-font-size: 30px;
    --percent-font-size: 40px;
}
```
