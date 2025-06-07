This page covers the issues that may arise within the usage of the program, explains what causes themn, and what should you do.

> [!IMPORTANT]
> This guide applies specifically to installations of v0.2.0 or above only.

## `WAFChallengeError` occasionally pops up

Occasionally, when you download a stream from a user, you may encounter `WAFChallengeError` raised by the program. There is no solid evidence for this one, but one possible reason is that it is just the site's prevention of handling bot requests to their server.

Based on testing so far, here are some possible temporary fixes.:
- Wait for a minute or two and try again.
- Use a VPN; or
- Set up `session_id_ss` and `tt_target_idc` in the config file. [[Guide]](https://github.com/Scoofszlo/tk3u8/wiki/Configuration/#grabbing-and-setting-up-sessionid_ss-andor-tt_target_idc)

## `StreamLinkNotFoundError` occurs

This one is likely to happen for those who live in the US region (and potentially nearby countries as well), or if you set `tt_target_idc` to `useast2a` in the config file. To explain `tt_target_idc` in simple terms, it is kinda like the server location that your account connects to. 

As I have observed, no stream links appear for any quality (original, uhd, hd, sd, etc.), causing this exception to occur. Below is an example from what gets scraped from source (with actual data removed).


```json
{
    "common": { "..." },
    "data": {
        "sd": {
            "main": {
                "flv": "https://pull-q5-sg01.fcdn.eu.tiktokcdn.com/stage/stream-0000000000000000000_sd.flv?expire=0000000000&sign=00000000000000000000000000000000",
                "hls": "",  // There should be an HLS link here, but the source only provides an empty string.
                "other_keys": "..."
            }
        },
        "ld": {
            "main": {
                "flv": "https://pull-q5-sg01.fcdn.eu.tiktokcdn.com/stage/stream-0000000000000000000_sd.flv?expire=0000000000&sign=00000000000000000000000000000000",
                "hls": "",  // There should be an HLS link here, but the source only provides an empty string.
                "other_keys": "..."
            }
        },
        "other_qualities": { "..." }
    }
}
```

To fix this issue, use VPN and/or avoid setting `tt_target_idc` in the config file. If you are using a VPN, the server that you should connect could be anywhere, as long as it is not the US servers or one nearby.

Alternatively, if one prefers not using VPN, you can set the `tt_target_idc` to any valid values such as `alisg` or `useast1a`. These are the valid values that I have tested and have work so far.

Both of these methods will fix this issue most likely, but you may encounter `WAFChallengeError` more often. Nevertheless, the guide for setting up `tt_target_idc` in your config file is available [here](https://github.com/Scoofszlo/tk3u8/wiki/Configuration/#grabbing-and-setting-up-sessionid_ss-andor-tt_target_idc).

## Program randomly finishes downloading

You may encounter issues wherein the program will stop downloading, with a message saying `Finished downloading username-20250101_120015-original.mp4...` even if you didn't do anything. My guess is that it could be a source issue. If the user's live stream is unstable, `ffmpeg` may abrutply end the downloading of stream. That's the pattern that I have observed for some time, but I still need some confirmation for this one. 

This issue is outside the scope of this program, so fixing it is impossibe in my end.

## `StreamDataNotFoundError` occurs

The cause of this exception is not yet confirmed due to limited testing, but I suspect that this is due to live restrictions. To fix this, you have to supply `sessionid_ss` in your config file. To set this up, refer to this [guide](https://github.com/Scoofszlo/tk3u8/wiki/Configuration/#grabbing-and-setting-up-sessionid_ss-andor-tt_target_idc).

## `HLSLinkNotFoundError` occurs

The cause of this issue is unknown. However, setting up `sessionid_ss` in your config file resolves this. Conversely, if you have already set `sessionid_ss` and  this error occurs, removing it may make things work again. I don't really know why, so I guess you kinda have to play with this one.

## See Also

- [Installation Guide](./installation)
- [Usage Guide](./usage)
- [Configuration Guide](./configuration)
- [Issues](./issues)
- ~~[API Reference]()~~
