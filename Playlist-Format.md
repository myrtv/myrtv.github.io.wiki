How to create a playlist:

 - Figure out what you want to make a playlist of.
 - Know a bit of web development (not required, but will really help)
 - Read the format template below.
 - Read the breakdown of the template further below.
 - Examine additional resources at the bottom.
 - Create your playlist.
 - Submit a [pull request](https://github.com/RePod/rtv/pulls) to get it added.

I'm not much for censorship and telling people what to like, but I'm more privy to generally acceptable playlists (bonus points if it uses YouTube). Eventually I'll figure out a solution for custom playlists without the repository.

---

```Javascript
{
    "info": {
        "name": "Playlist title",
        "start_epoch_gtm": 0,
        "end_epoch_gtm": 0,
        "service": "youtube"
    },
    "playlist": [
        {
            "name": "Video Title",
            "duration": 420,
            "qualities": [
                {"src": "dQw4w9WgXcQ"},
                {...}
            ]
        },
        {...}
    ]
}
```

The playlist has and requires two top-level sections: `info` and `playlist`. They both contain what they say on the tin.

In this example snippet, `info.service` is `youtube` so `playlist[0].qualities[0].src` is just the video ID (explained below).

Info section
---

| Key | Type | Example | Description |
|-----|---|---|---|
| `name` | `string` | *Top 10 Anime Battles* | The title of the playlist, or like a channel. Whatever! <sup>1</sup> |
| `start_epoch_gtm` | `integer` | 1488329934 | [Epoch/UNIX time](https://en.wikipedia.org/wiki/Unix_time) to sync the playlist and wrap to. <sup>2</sup> |
| `end_epoch_gtm` | `integer` | 0 | Same as above, but the intended end time. Currently unused. |
| `service` | `string` | `youtube` | Indicates this playlist uses the YouTube HTML5 player. <sup>3</sup> |

<sup>1 Can be empty, `"name": ""`.</sup>    
<sup>2 Optional, otherwise it will sync to literally 0 (Thursday, 1 January 1970 00:00:00).</sup>    
<sup>3 Optional, otherwise playlists will use the HTML5 player which accepts direct links to videos like *.mp4*.</sup>

All properties except `service` and `end_epoch_gtm` are **required**, even if *empty* or *0*. Basically fill out the best you can.

Playlist section
---

| Key | Type | Example | Description |
|-----|---|---|---|
| `name` | `string` | *Number 10* | The title of the item. <sup>1</sup> |
| `duration` | `integer` | 420 | Duration, in seconds, of the item. <sup>2</sup> |
| `qualities` | `array` | `[...]` | Contains the sources to load. |
| `qualities{}[#]` | `object` | `{"src":"vid.mp4"}` | The source. <sup>3</sup> |

<sup>1 Can be empty, `"name": ""`.</sup>    
<sup>2 ***Required***, used to determine loop and sync status. A wrong value will cause an incorrect sync and in some cases skip parts or all of an item.</sup>    
<sup>3 ***Required***. If `info.service` is `youtube`, the value is just the video ID: `{"src": "dQw4w9WgXcQ"}`</sup>


Additional resources
---

 - [Current playlists/examples](https://github.com/RePod/rtv/tree/gh-pages/playlists)
 - [Questionable playlist generators](https://github.com/RePod/rtv/tree/gh-pages/js)
   - I whipped these up as a stop-gap to get things rolling, they're definitely not the best.
   - Most if not all require *jQuery* (`$`) in the global namespace.