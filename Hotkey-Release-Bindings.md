There are 3 specific keyboard buttons being hardcoded to be tracked (for a combination of press-down and release) in order to send respective commands once all keyboard buttons are released (thus tracking which buttons had been pressed for a specific key combination until all buttons are released). If you are using foot pedal, you would need to bind the press/release of a foot pedals to emulate a keyboard key press/release.

- Alt (Left key)
- Space (Middle Key)
- Ctrl (Right Key)

This gives the possibility of `2^3 - 1 = 7` combinations of commands available from 3 given keys.

Below are the following key combinations and resulting commands available (wip, up for consideration).

- [Left] = 'prevStep': Will go to previous slide in entire slideshow.
- [Right] = 'nextStep' Will go to next slide in entire slideshow.
- ~[Middle|Right] = 'nextSong'~
- ~[Left|Middle] = 'prevSong'~
- [Left|Middle|Right] = 'cancel' Do nothing/cancel.
- ~[Middle] = 'select'~
- ~[Left|Right] = ''~


