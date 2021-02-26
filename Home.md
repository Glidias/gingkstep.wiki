Gingkstep (https://gingkstep.herokuapp.com/) is a simple working proof of concept website/ potential app-suite meant to deliver content of information or songs with lyrics/chords split up into individual slides that can be connected via Kahoot!-like sessions (joining via a simple Session ID Pin on web browser) to quickly synchronize slide presentation viewing across devices.  

### How to links:

Viewing/Hosting: https://github.com/Glidias/gingkstep/wiki/Gingkstep-Usage

Currently, your content/songs are compiled and prepared on a separate 3rd party website service called gingkoapp.com (currently not maintained by me) to store them as card-like documents. Each card (or each paragraph in a song's card) may split into individual song slides via syntax writing conventions as presented in this link:

Authoring: https://github.com/Glidias/gingkstep/wiki/Gingko-Usage

___________________

# Current Features (Phase 1):

- Song lyric-chord formats of ChordPro, Ultimate Guitar and Plain text.
- Transposition, and capo key changes of displayed chords at both runtime (locally) or done beforehand at prep-time to be loaded.
- Locally toggle display chords/ lyrics+chords only.
- Current chord notation formats supported for processing and display are: Letter, Roman, and Nashville based chords. (eg. Major: `Bb`, `bVII`, `b7`,  or Minor: `Bbm`, `bvii`, `b7m` ). As far as notation is concerned, these can be mixed and matched within the same song with no restrictions.
   - [ ] (note: multiple (double/triple) flats/sharps not supported at the moment!). See link https://github.com/Glidias/gingkstep/wiki/%5BTECH%5D-Keys-and-Enharmony#current-limitations for more information.
- Modulation (key changes) within the same song.
- [ ] To be done: Default hot-key setups for slide navigations to support link-up to foot pedals with keyboard bindings.

## Phase 1.5 Roadmap

- Gingkstep: Better UX smooth scrolling options beyond stepping.

# Phase 2 Roadmap (future considerations)

General approach beyond Phase 1 is to avoid a single monolithic application with feature-creep, but to have separate modules (beyond Gingkstep's basic slideshow viewing utility) to be served online for any extra features/functions.

- Customizable hot-keys bindings for Gingkstep's Slide Overview/Slideshow slide navigations saved to device local storage
- Inhouse card/slide song editor
- Printable format viewer
- Markato format 
   - Blog post: https://julianrosenblum.medium.com/markato-what-online-chord-charts-should-be-a431cb246057
   - Github link: https://github.com/jsrmath/markato
   - Sample app: https://markato.studio/
   - Frankly, this is a very dated but somewhat underrated format that could serve as an alternative (but very readable, imo) form of lyric/chord notation. (particularly with syntax support for defining alternative chord variations).
   - To be exportable to Chord pro or other (Plain text) formats.
- Instrument-specific chord charts diagrams with Chord-only/sheet display.
- Gingkstep: Security/load balancing, etc.