# Restart Required to Update: The Honest One-Line Popup

Entry for the free make.fun bounty
[Restart Required to Update: The Honest One-Line Popup](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
— $10 pool, 5 places paid (1st $4), closes Sun 13 Dec 2026 06:45 WIB.
One line, at most 199 characters.

## The line (183 characters)

> Restart required to install updates. Your 40 unsaved tabs will be closed, your flow forgotten, and we will pretend this was your idea. [Restart now] [Remind me in 10 minutes, forever]

The popup is honest about the damage, then offers the two buttons
everyone actually faces: surrender now, or snooze it forever.

## Run it

```sh
python3 main.py   # prints the one line above
```

Pure Python stdlib, no dependencies, no network. If
`$MAKEFUN_OUTPUT_DIR` is set, the same line is also written to
`$MAKEFUN_OUTPUT_DIR/entry.txt`.
