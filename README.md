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
│ Esc  │A/Shft│S/Ctl │D/Opt │F/Cmd │  G   │     │  H   │J/Cmd │K/Opt │L/Ctl │;/Shft│  '   │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Ctrl │  Z   │  X   │  C   │  V   │  B   │     │  N   │  M   │  ,   │  .   │  /   │  -   │
└──────┴──────┴──────┴──────┴──────┴──────┘     └──────┴──────┴──────┴──────┴──────┴──────┘
                     ┌──────┬──────┬──────┐     ┌──────┬──────┐
                     │Bk/NAV│Shift │RClick│     │Shift │Sp/SYM│
                     └──────┼──────┼──────┤     ├──────┼──────┘
                            │Es/NUM│Click │     │Enter │
                            └──────┴──────┘     └──────┘
```

- `A/Shft`, `S/Ctl`, `D/Opt`, `F/Cmd` and `J/Cmd`, `K/Opt`, `L/Ctl`, `;/Shft`: tap for the key, hold for the
  modifier. Use the hand opposite the letter you want: Cmd + C is hold J, press C. To repeat a letter, tap it, then hold it.
- Each thumb also has a Shift, with no pause needed, so capitals can use the hand opposite the letter.
- `Sp/SYM`: tap for Space, hold for the symbol layer.
- `Bk/NAV`: tap for Backspace, hold for the navigation layer. Tap then hold to repeat Backspace.
- `Es/NUM`: tap for Esc, hold for the number pad.
- `A/Shft` and `;/Shft` go by time alone: held for 0.2 s they are Shift, let go sooner they type their tap. Keys
  pressed meanwhile wait, then come out with the right case.
- The other holds only work after a short pause in typing: 0.2 s since the last key for the layer keys, 0.25 s for the
  home row Ctrl, Opt and Cmd. Pressed sooner than that, they always type their tap.
- **Caps word: press F and J together.** Letters come out as capitals until you press Space, Enter or almost
  any other key. Letters, digits, `_` and Backspace keep it on, so `MAX_RETRY_2` works in one go. `-` ends it.

## SYM (hold Space, right thumb)

```text
┌──────┬──────┬──────┬──────┬──────┬──────┐     ┌──────┬──────┬──────┬──────┬──────┬──────┐
│      │      │      │      │      │      │     │      │      │      │      │      │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│      │  !   │  @   │  #   │  $   │  %   │     │  ^   │  &   │  *   │  (   │  )   │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Esc  │  `   │  ~   │  {   │  }   │  |   │     │  _   │  -   │  =   │  +   │  '   │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Ctrl │      │      │  [   │  ]   │  \   │     │      │  :   │      │      │  "   │      │
└──────┴──────┴──────┴──────┴──────┴──────┘     └──────┴──────┴──────┴──────┴──────┴──────┘
                     ┌──────┬──────┬──────┐     ┌──────┬──────┐
                     │ Bksp │Shift │RClick│     │Shift │[HOLD]│
                     └──────┼──────┼──────┤     ├──────┼──────┘
                            │ Esc  │Click │     │Enter │
                            └──────┴──────┘     └──────┘
```

- `(` and `)` are on O and P.
- The top row matches Shift + number, so `!` to `)` are in the columns you already know.
- `{ }` and `[ ]` are under the left middle and index fingers.
- `;` `,` `.` `/` and their shifted versions stay on the base layer.

## NAV (hold Backspace, left thumb)

```text
┌──────┬──────┬──────┬──────┬──────┬──────┐     ┌──────┬──────┬──────┬──────┬──────┬──────┐
│      │      │      │      │      │      │     │      │      │      │      │      │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Caps │ Esc  │ Mute │ Vol- │ Vol+ │ Tab  │     │ Home │ PgDn │ PgUp │ End  │ Del  │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Esc  │Shift │ Ctrl │ Opt  │ Cmd  │      │     │  ←   │  ↓   │  ↑   │  →   │Enter │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Ctrl │      │      │      │      │      │     │      │      │      │      │      │      │
└──────┴──────┴──────┴──────┴──────┴──────┘     └──────┴──────┴──────┴──────┴──────┴──────┘
                     ┌──────┬──────┬──────┐     ┌──────┬──────┐
                     │[HOLD]│Shift │RClick│     │Shift │ Tab  │
                     └──────┼──────┼──────┤     ├──────┼──────┘
                            │ Esc  │Click │     │Enter │
                            └──────┴──────┘     └──────┘
```

- Arrows are on H J K L, as in vim. The key above each one goes further the same way: Home, Page Down,
  Page Up, End.
- The trackball scrolls while this is held.
- Space is Tab here. With Cmd (F) held as well, it switches apps.
- The left home row holds Shift, Ctrl, Opt and Cmd, so Cmd + arrow and Shift + Opt + arrow are easy.

## NUM (hold Esc, left thumb)

```text
┌──────┬──────┬──────┬──────┬──────┬──────┐     ┌──────┬──────┬──────┬──────┬──────┬──────┐
│      │      │      │      │      │      │     │      │      │      │      │      │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│      │      │      │      │      │      │     │  /   │  7   │  8   │  9   │  *   │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Esc  │Shift │ Ctrl │RC/Opt│Cl/Cmd│      │     │  -   │  4   │  5   │  6   │  +   │      │
├──────┼──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┼──────┤
│ Ctrl │      │      │      │      │      │     │  .   │  1   │  2   │  3   │  =   │      │
└──────┴──────┴──────┴──────┴──────┴──────┘     └──────┴──────┴──────┴──────┴──────┴──────┘
                     ┌──────┬──────┬──────┐     ┌──────┬──────┐
                     │ Bksp │Shift │RClick│     │Shift │  0   │
                     └──────┼──────┼──────┤     ├──────┼──────┘
                            │[HOLD]│Click │     │Enter │
                            └──────┴──────┘     └──────┘
```

- The right hand is a number pad, with 0 on the right thumb and `/ * - + . =` around the digits.
- The trackball moves the pointer at half speed while this is held. Tap F to click, D to right-click.
- `RC/Opt`, `Cl/Cmd`: tap for the mouse button, hold for the modifier. With `Shift` and `Ctrl` that puts all four
  modifiers where they are on the base layer, so Cmd + 7 is hold F, press U. Drag with the `Click` thumb key.

## Bluetooth (hold Backspace and Esc together, left thumb)

- 1, 2 and 3 on the number row pick paired computer 1, 2 or 3.
- The far right key of the number row erases the pairing for the computer in use.
- If the keyboard shows as connected but nothing types and the pointer won't move, it is on another computer's
  slot. Pick slot 1 again.

## On a smaller board

| Board | What goes away | What it takes |
|---|---|---|
| 3x6 | Number row | A new place for the Bluetooth keys; digits are on NUM |
| 3x5 | Number row and both outer columns | The same; Shift is on the thumbs and home row, Ctrl on the home row, the rest on SYM and NAV |

Smaller boards usually have fewer thumb keys too, so Enter and the mouse buttons may go too. Enter is also
on NAV, and the mouse buttons are also on NUM.

## Changing it

The keymap is [`config/charybdis.keymap`](config/charybdis.keymap). Pushing a change builds new firmware in
GitHub Actions, which then has to be installed. Keymap changes go on the right half, which handles the keys
for both.
