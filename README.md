# reelwright-media

Public hosting for media that a video provider can only fetch by URL. [reelwright](https://github.com/wighawag/reelwright) publishes here, content-addressed (`clips/<sha256>.mp4`), the blocking clips (grey mannequins on a grid floor, rendered from a shot's blocking file) that it passes to Seedance as motion references.

Nothing else is published here: cast and set images are sent inline, never by URL. Files are written by the reelwright adapter `byteplus/seedance-2.5` (adapter option `mediaRepo`); do not edit by hand.
