## About GingkoApp

GingkoApp is a separate 3rd-party service to manage documents (not managed by me). Currently, this is an interim solution at the moment and the intention is to develop a similar program later on with built-in song previewing functions and user account storage. It's using a rather old legacy version of the application that is no longer maintained (and may have some small leftover bugs) but has the current capability to publicly publish a given URL, which can be read by the Gingkstep application to open a "tree" of documents in which the songs can be processed and loaded is being used.

## Syntax conventions

Below is the screenshot on how to arrange your songs or slideshow content.

![image](https://user-images.githubusercontent.com/190195/109251079-d05fe280-7825-11eb-8777-d3d9714f011e.png)

Currently (at the moment), the Gingkstep parser only support processing 2 levels deep worth of content (no deeper). So, the root level cards (first column) consist of each song of the song list, and the secondary level under root (second column) consist of the child lyrics slides under each song. 

## Determine songs

To determine whether a Gingko card is a song (that has lyrics and potentially chords), the first child card (in the 2nd column) must have textual content written in a certain way to identify it as a song to be parsed via a song parser. Any subsequent sibling cards after the first child will be assumed to use the same parser so you only need to identify the first child card with the associated parser. This typically involves using the backtick character 3 times on the first line (and potentially last line) of the card text to identify a song to be parsed.  (Note: backtick character is the `~` tilde key typically found to the left of the number row key `1` on the keyboard)

#### Regular chord sheets (fixed-width preview)

    ```
           Am         C/G        F          C
    Let it be, let it be, let it be, let it be
    C                G              F  C/E Dm C
    Whisper words of wisdom, let it be
    ```

#### Ultimate Guitar chord sheets (fixed-width preview)

    ```ug
    [Chorus]
           Am         C/G        F          C
    Let it be, let it be, let it be, let it be
    C                G              F  C/E Dm C
    Whisper words of wisdom, let it be


#### Chord pro format (fixed-width preview)

    ```
    {title: Let it be}
    {subtitle: ChordSheetJS example version}

    {comment: Chorus}

    Let it [Am]be, let it [C/G]be, let it [F]be, let it [C]be
    [C]Whisper words of [G]wisdom, let it [F]be [C/E] [Dm] [C]
    ````


#### Chord pro format (alternative format: non-fixed-width preview)

    ```
    {title: Let it be}
    {subtitle: ChordSheetJS example version}

    {comment: Chorus}

    Let it [Am]be, let it [C/G]be, let it [F]be, let it [C]be
    [C]Whisper words of [G]wisdom, let it [F]be [C/E] [Dm] [C]



## Can Gingko/Gingkstep be used to store general slide information (ie. non-songs?

Yes, this should be possible. Just avoid use the syntax conventions associated with identifying songs so it won't get parsed by the associated song parsers.

## Extra parser parameters for song parsers

# More links on GingkoApp.

Usage video:
https://www.youtube.com/watch?v=njlfbpo_ebY&feature=emb_title