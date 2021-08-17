Welcome to the digital-stickerbomb wiki!

# Project Overview

If you're like me, you have a lot of stickers/patches/challenge coins/poker chips just from having them. And for stickers, well, I really don't like sticking them to something - what happens if I need to get rid of the thing they're stuck to? What if I lose the whole thing? Here's the idea: a digital "stickerbomb" board that allows you to generate a digital version for yourself.

## Flow

1. ingest many individual scanned stickers/patches/coins/whatevers (for simplicity, we'll just call them stickers)
2. generate bounding boxes for actual content areas
    * easy: user draws the bounding box
    * advanced: automatically calculate bounding boxes based on image alpha/edge detection/chroma key/etc
3. distribute images throughout a canvas with the following modifiable parameters
    * randomness of tilt/rotation for each sticker
    * randomness of distribution offset for each sticker
    * randomness of overlap for each sticker (negative overlap would be spacing apart)
    * how many layers of stickers
    * tileable pattern
    * background image
    * drop shadows to emulate z depth (material design style)
4. export result

## Use cases
* digital velcro board for people with lots of patches - display on an always on display?
* a way to quickly make a polaroid collage thing
* custom tileable wraps/wallpapers/gift wraps
* a unique wallpaper for your computer