# Charybdis 4x6 keymap

ZMK firmware config for a wireless split Charybdis with the trackball on the right half, laid out for coding.
A layer is a second set of meanings for the same keys, active while you hold a thumb key. Every letter, digit
and symbol can be typed without the number row or the outer columns, to try out a 3x6 or 3x5 layout.

## Base

```text
┌──────┬──────┬──────┬──────┬──────┬──────┐     ┌──────┬──────┬──────┬──────┬──────┬──────┐
│ Esc  │  1   │  2   │  3   │  4   │  5   │     │  6   │  7   │  8   │  9   │  0   │ Bksp │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Tab  │  Q   │  W   │  E   │  R   │  T   │     │  Y   │  U   │  I   │  O   │  P   │  \   │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│Shift │  A   │  S   │  D   │  F   │  G   │     │  H   │  J   │  K   │  L   │  ;   │  '   │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Ctrl │  Z   │  X   │  C   │  V   │  B   │     │  N   │  M   │  ,   │  .   │  /   │  -   │
└──────┴──────┴──────┴──────┴──────┴──────┘     └──────┴──────┴──────┴──────┴──────┴──────┘
                     ┌──────┬──────┬──────┐     ┌──────┬──────┐
                     │ Opt  │Bk/NUM│ NAV  │     │ Cmd  │Sp/SYM│
                     └──────┼──────┼──────┤     ├──────┼──────┘
                            │Click │RClick│     │Enter │
                            └──────┴──────┘     └──────┘
```

- `Sp/SYM`: tap for Space, hold for the symbol layer.
- `Bk/NUM`: tap for Backspace, hold for the number pad. Tap then hold to repeat Backspace.
- `NAV`: hold for the navigation layer. Let go to return to typing.
- **Caps word: press F and J together.** Letters come out as capitals until you press Space, Enter or almost
  any other key. Letters, digits, `_` and Backspace keep it on, so `MAX_RETRY_2` works in one go. `-` ends it.

## SYM (hold Space)

```text
┌──────┬──────┬──────┬──────┬──────┬──────┐     ┌──────┬──────┬──────┬──────┬──────┬──────┐
│      │      │      │      │      │      │     │      │      │      │      │      │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│      │  !   │  @   │  #   │  $   │  %   │     │  ^   │  &   │  *   │  (   │  )   │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│Shift │  `   │  ~   │  {   │  }   │  |   │     │  _   │  -   │  =   │  +   │  '   │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Ctrl │      │      │  [   │  ]   │  \   │     │      │  :   │      │      │  "   │      │
└──────┴──────┴──────┴──────┴──────┴──────┘     └──────┴──────┴──────┴──────┴──────┴──────┘
                     ┌──────┬──────┬──────┐     ┌──────┬──────┐
                     │ Opt  │ Bksp │ NAV  │     │ Cmd  │ held │
                     └──────┼──────┼──────┤     ├──────┼──────┘
                            │Click │RClick│     │Enter │
                            └──────┴──────┘     └──────┘
```

- The trackball moves the pointer at half speed while this is held.
- The top row matches Shift + number, so `!` to `)` are in the columns you already know.
- `{ }` and `[ ]` are under the left middle and index fingers.
- `;` `,` `.` `/` and their shifted versions stay on the base layer.

## NAV (hold the left thumb key)

```text
┌──────┬──────┬──────┬──────┬──────┬──────┐     ┌──────┬──────┬──────┬──────┬──────┬──────┐
│  F1  │  F2  │  F3  │  F4  │  F5  │  F6  │     │  F7  │  F8  │  F9  │ F10  │ F11  │ F12  │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Caps │ Esc  │ Mute │ Vol- │ Vol+ │ Tab  │     │ Home │ PgDn │ PgUp │ End  │ Del  │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│Shift │ Ctrl │ Opt  │ Cmd  │Shift │      │     │  ←   │  ↓   │  ↑   │  →   │Enter │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Ctrl │      │      │      │      │      │     │      │      │      │      │      │      │
└──────┴──────┴──────┴──────┴──────┴──────┘     └──────┴──────┴──────┴──────┴──────┴──────┘
                     ┌──────┬──────┬──────┐     ┌──────┬──────┐
                     │ Opt  │ Bksp │ held │     │ Cmd  │Space │
                     └──────┼──────┼──────┤     ├──────┼──────┘
                            │Click │RClick│     │Enter │
                            └──────┴──────┘     └──────┘
```

- Arrows are on H J K L, as in vim. The key above each one goes further the same way: Home, Page Down,
  Page Up, End.
- The trackball scrolls while this is held.
- The left home row holds Ctrl, Opt, Cmd and Shift, so Cmd + arrow and Shift + Opt + arrow are easy.

## NUM (hold Backspace)

```text
┌──────┬──────┬──────┬──────┬──────┬──────┐     ┌──────┬──────┬──────┬──────┬──────┬──────┐
│      │ BT1  │ BT2  │ BT3  │      │      │     │      │      │      │      │      │BTclr │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│      │  F1  │  F2  │  F3  │  F4  │  F5  │     │  /   │  7   │  8   │  9   │  *   │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│Shift │  F6  │  F7  │  F8  │  F9  │ F10  │     │  -   │  4   │  5   │  6   │  +   │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Ctrl │ F11  │ F12  │      │      │      │     │  .   │  1   │  2   │  3   │  =   │      │
└──────┴──────┴──────┴──────┴──────┴──────┘     └──────┴──────┴──────┴──────┴──────┴──────┘
                     ┌──────┬──────┬──────┐     ┌──────┬──────┐
                     │ Opt  │ held │ NAV  │     │ Cmd  │  0   │
                     └──────┼──────┼──────┤     ├──────┼──────┘
                            │Click │RClick│     │Enter │
                            └──────┴──────┘     └──────┘
```

- The right hand is a number pad, with 0 on the right thumb and `/ * - + . =` around the digits.
- The left hand has the F-keys. `BT1` to `BT3` pick a paired computer.
- `BTclr`, which erases a pairing, is in the far corner, away from the `BT` keys.

## On a smaller board

| Board | What goes away | What it takes |
|---|---|---|
| 3x6 | Number row | Nothing new: digits are on NUM |
| 3x5 | Number row and both outer columns | A new home for Shift and Ctrl on the base layer, usually by holding home-row letters |

Smaller boards usually have fewer thumb keys too, so Enter and the mouse buttons may also need to move. Enter
is already on NAV.

## Changing it

The keymap is [`config/charybdis.keymap`](config/charybdis.keymap). Pushing a change builds new firmware in
GitHub Actions, which then has to be installed. Keymap changes go on the right half, which handles the keys
for both.
