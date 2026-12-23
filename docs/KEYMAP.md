# TOTEM keymap

[config/totem.keymap](../config/totem.keymap) is the active map. Read each row left to right as viewed from above. `|` separates the halves, `-` blocks a key, and `~` falls through to the next active layer. Pairs below are **tap:hold** (the reverse of ZMK's binding arguments).

## BASE · layer 0

```text
     Q       W       E        R        T          | Y        U        I        O      P
     A:GUI   S:Alt   D:Ctrl   F:Shift  G          | H        J:Shift  K:Ctrl   L:Alt  SQT:SEMI
F2   Z       X       C        V        B          | N:SYM    M        Comma    Dot    /:Backslash  F4
                     Esc      Tab:SYM  Space:NAV  | Bspc:SCROLL Del   Enter
```

Home-row modifiers use the side shown. Tap SQT for an apostrophe, hold for semicolon. Home-row mods, punctuation pairs and the NAV F4:F2 pair are tap-preferred at 150 ms. Layer taps use ZMK's separate layer-tap timing.

## NAV · layer 1 — hold Space

```text
       KP+  1  2    3       (    | )      Home   Up     End    PgUp
       KP-  4  5    6       0    | Equal  Left   Down   Right  PgDn
Home   KP*  7  8    9       Dot  | -      Caps   -      -      -     End
               KP/  F4:F2   ~    | Bspc   Del    Enter
```

Digits are regular number keys. Only the `KP` operators use keypad codes.

## SYM · layer 2 — hold Tab or N

```text
   ()  []  {}  Grave      Tilde       | Caret  F1  F2   F3   F4
   !   @   #   $          Pipe        | ~      F5  F6   F7   F8
-  %   ^   &   Backslash  Underscore  | ~      F9  F10  F11  F12  -
           -   -          -           | -      -   -
```

Each bracket macro types the pair and sends Left once to put the cursor inside. Editors with automatic pairing may handle this differently.

## BLU · layer 3 — Space + Backspace from BASE only

Press the two inner thumbs (positions 34 and 35) within 50 ms and keep both down. Release the chord to leave BLU. Profile selection and media actions are immediate.

```text
        BT0  BT1  BT2  BT3  BT4    | -      -     -     Clear*  -
        -    -    -    -    -      | -      Vol-  Vol+  Dim     Bright
-       -    -    -    -    Boot*  | Boot*  -     -     -       -       -
                  Reset*  ~  ~     | ~      ~     Reset*
```

**Starred actions require a one-second hold of the action key.** A short tap does nothing. Release the action key first to cancel before the threshold; releasing just the thumbs is not a cancellation mechanism.

- **O** clears the active Bluetooth profile's bond, not all profiles. Re-pairing that host will be necessary.
- **B / N** enter the left / right bootloader respectively.
- **Esc / Enter** reboot the left / right half respectively, without a settings reset.

## SCROLL · layer 4 — hold Backspace

```text
   -  -  -  -  -  | -  Home    End     PgDn    PgUp
   -  -  -  -  -  | -  WheelL  WheelR  WheelD  WheelU
-  -  -  -  -  -  | -  -       -       -       -       -
         -  -  -  | -  -       -
```

Layer 5 remains transparent and has no activator.
