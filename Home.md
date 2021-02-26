Gingkstep is a simple working proof of concept website/ potential-app meant to deliver content of information or songs with lyrics/chords split up into individual slides that can be easily connected via Kahoot!-like sessions (joining via a simple Session ID Pin) to synchronize slide presentation viewing across devices. Currently, your content/songs are compiled and prepared on a separate 3rd party website service called gingkoapp.com (currently not maintained by me) to store them as card-like documents. Each card (or each paragraph in a song's card) may split into individual song slides via some syntax writing conventions as presented in this link: https://github.com/Glidias/gingkstep/wiki/Gingko-Usage

# Application usage

## Start screen

![image](https://user-images.githubusercontent.com/190195/109257171-87faf180-7832-11eb-8b7f-72a5c61a643c.png)

Click Load to attempt to load a tree and view slides in the Slides Overview screen

## Slides Overview Screen

![image](https://user-images.githubusercontent.com/190195/109265476-96043e80-7841-11eb-98db-bf6eb0d440f3.png)

`Click on a slide card` to navigate straight to it and make it the "active' slide. `Left/right keys`/`Swipe left/right` to consider selection of songs by browsing to them. `Up/down keys`/`Swipe up/down` to navigate up/down slide cards within the same song slide to activate them, or use the `down` key-ward motion to activate into a given song currently being browsed upon for consideration into it's first header slide.

The below button will return back the screen view to the currently "active" slide. Or use the `up` key-ward motion to do this.
![image](https://user-images.githubusercontent.com/190195/109266882-9e5d7900-7843-11eb-8085-c717f10d07ba.png)

## Tray Menu

![image](https://user-images.githubusercontent.com/190195/109267109-057b2d80-7844-11eb-9559-bef5cebfb76c.png)

Options here are pretty self explanatory. Toggle `Show Chords?` to view any available chords and any local (client-side-only) transposition/capo options. You can locally transpose chord notations to a different key and it won't affect other users in a given hosted session. As of now, usage of capo: `Use Capo?` is a global setting to apply to all songs and you may check it on if you wish to. But different songs can be transposed locally to a different key of your choosing.

To host a session, click on `Host Session`. A session pin can be provided.

## Full screen Slideshow

![image](https://user-images.githubusercontent.com/190195/109267254-39eee980-7844-11eb-9889-eddaa4b718aa.png)

 `Left/right keys`/`Swipe left/right` to navigate to next/previous slides.


## Sharing song library links

As of now, the approach isn't too elegant...

Examples:

`https://gingkstep.herokuapp.com/?s=g1zdt6`
`https://gingkstep.herokuapp.com/?s=g1zdt6&autoload`

where `?s={tree_id}` is used to set the respective default-entered tree id, and `&autoload` suffix can be used to automatically attempt to navigate into the Slide Overview upon loading the link.