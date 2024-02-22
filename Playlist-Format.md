How to create a playlist:

#### 'Easy' way

 - [Tools](https://github.com/myrtv/myrtv.github.io/tree/master/tools).

#### Not easy way

 - Figure out what you want to make a playlist of.
 - Know a bit of web development (not required, but will really help)
 - Read the format template below.
 - Read the breakdown of the template further below.
 - Examine additional resources at the bottom.
 - Create your playlist.

Finally, add to your [[Custom Channels]] (recommended) or [request it to be added](https://github.com/myrtv/myrtv.github.io/pulls)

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

The playlist has and requires two aptly named top-level sections: `info` and `playlist`.

In this example snippet, `info.service` is `youtube` so `playlist[0].qualities[0].src` is just the video ID (explained below).

Info section
---

| Key | Type | Example | Description |
|-----|---|---|---|
| `name` | `string` | *Top 10 Anime Battles* | The title of the playlist, or like a channel. Whatever! <sup>1</sup> |
| `start_epoch_gtm` | `integer` | 1488329934 | [Epoch/UNIX time](https://en.wikipedia.org/wiki/Unix_time) to sync the playlist and wrap to. <sup>2</sup> |
| `end_epoch_gtm` | `integer` | 0 | Same as above, but the intended end time. Currently unused. |
| `service` | `string` | `youtube` | Indicates this playlist uses the YouTube HTML5 player. <sup>3</sup> |
| `shuffle` | `boolean` | `true` | Indicates this playlist should shuffle each loop. <sup>4</sup> |

<sup>1 Can be empty, `"name": ""`.</sup>    
<sup>2 Optional, otherwise it will sync to literally 0 (Thursday, 1 January 1970 00:00:00).</sup>    
<sup>3 Optional, otherwise playlists will use the HTML5 player which accepts direct links to videos like *.mp4*.</sup>    
<sup>4 The shuffle is based on the number of loops made, each loop will have a unique shuffle.</sup>

`name` is the only one **required**, even if *empty* or *0*. `service` must be set properly if using a service like YouTube.

Playlist section
---

| Key | Type | Example | Description |
|-----|---|---|---|
| `name` | `string` | *Number 10* | The title of the item. <sup>1</sup> |
| `duration` | `integer` | 420 | Duration, in seconds, of the item. <sup>2</sup> |
| `qualities` | `array` | `[...]` | Contains the sources to load. |
| `qualities{}[#]` | `object` | `{"src":"vid.mp4"}` | The source. <sup>3</sup> |
| `player` | `string` | `dailymotion` | Override the playlist's `player`<sup>3</sup> for the item. <sup>4</sup> |
| `src` | `string` | `ABcdEFg` | Shorthand ID for providers (i.e. YT) when using appropriate `player`. <sup>3</sup> | 

<sup>1 Can be empty, `"name": ""`.</sup>    
<sup>2 ***Required***, used to determine loop and sync status. A wrong value will cause an incorrect sync and in some cases skip parts or all of an item.</sup>    
<sup>3 ***Required***. If `info.service` is `youtube`, the value is just the video ID: `{"src": "dQw4w9WgXcQ"}`</sup>    
<sup>4 Allows mixing multiple providers in a single playlist.</sup>

If `info.player` is `youtube` then any entry with a `src` will use that as the YT ID. If an individual item has a `player` as i.e. `html5` the player will automatically swap for that item and obey that player's (`html5`) rules and return to the playlist's `player` once an item is reached that requires it.


Additional resources
---

 - [Playlist generation and conversion tools](https://github.com/myrtv/myrtv.github.io/tree/master/tools)
 - [Current playlists/examples](https://github.com/myrtv/myrtv.github.io/tree/master/playlists)