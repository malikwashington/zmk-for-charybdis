# Custom 3x5 keymap

Layout for a custom wireless split board with a trackball on the right half: 35 keys, 3x5 on each side, three
thumb keys on the left (two above one) and two in a row on the right. The layout for the current 4x6 Charybdis is on the `coding-layers`
branch, and a version with the outer columns is on `3x6`.

A layer is a second set of meanings for the same keys, active while you hold a thumb key.

## Base

```text
┌──────┬──────┬──────┬──────┬──────┐     ┌──────┬──────┬──────┬──────┬──────┐
│  Q   │  W   │  E   │  R   │  T   │     │  Y   │  U   │  I   │  O   │  P   │
├──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┤
│A/Shft│S/Ctl │D/Opt │F/Cmd │  G   │     │  H   │J/Cmd │K/Opt │L/Ctl │;/Shft│
├──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┤
│  Z   │  X   │  C   │  V   │  B   │     │  N   │  M   │  ,   │  .   │  /   │
└──────┴──────┴──────┴──────┴──────┘     └──────┴──────┴──────┴──────┴──────┘
              ┌──────┬──────┐            ┌──────┬──────┐
              │Bk/NAV│Click │            │Enter │Sp/SYM│
              └──────┼──────┤            └──────┴──────┘
                     │Es/NUM│
                     └──────┘
```

- `A/Shft`, `S/Ctl`, `D/Opt`, `F/Cmd` and `J/Cmd`, `K/Opt`, `L/Ctl`, `;/Shft`: tap for the key, hold for the
  modifier. Use the hand opposite the letter you want: Cmd + C is hold J, press C. To repeat a letter, tap it, then hold it.
- `Sp/SYM`: tap for Space, hold for the symbol layer.
- `Bk/NAV`: tap for Backspace, hold for the navigation layer. Tap then hold to repeat Backspace.
- `Click` is the left mouse button. Right-click is on NUM.
- `Es/NUM`: tap for Esc, hold for the number pad.
- `A/Shft` and `;/Shft` go by time alone: held for 0.2 s they are Shift, let go sooner they type their tap. Keys
  pressed meanwhile wait, then come out with the right case.
- The other holds only work after a short pause in typing: 0.2 s since the last key for the layer keys, 0.25 s for the
  home row Ctrl, Opt and Cmd. Pressed sooner than that, they always type their tap.
- **Caps word: press F and J together.** Letters come out as capitals until you press Space, Enter or almost
  any other key. Letters, digits, `_` and Backspace keep it on, so `MAX_RETRY_2` works in one go. `-` ends it.

## SYM (hold Space, right thumb)

```text
┌──────┬──────┬──────┬──────┬──────┐     ┌──────┬──────┬──────┬──────┬──────┐
│  !   │  @   │  #   │  $   │  %   │     │  ^   │  &   │  *   │  (   │  )   │
├──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┤
│  `   │  ~   │  {   │  }   │  |   │     │  _   │  -   │  =   │  +   │  '   │
├──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┤
│      │      │  [   │  ]   │  \   │     │      │  :   │      │      │  "   │
└──────┴──────┴──────┴──────┴──────┘     └──────┴──────┴──────┴──────┴──────┘
              ┌──────┬──────┐            ┌──────┬──────┐
              │ Bksp │Click │            │Enter │[HOLD]│
              └──────┼──────┤            └──────┴──────┘
                     │ Esc  │
                     └──────┘
```

- `(` and `)` are on O and P. `'` is on `;`, and `-` is on J.
- The top row matches Shift + number, so `!` to `)` are in the columns you already know.
- `{ }` and `[ ]` are under the left middle and index fingers.
- `;` `,` `.` `/` and their shifted versions stay on the base layer.

## NAV (hold Backspace, left thumb)

```text
┌──────┬──────┬──────┬──────┬──────┐     ┌──────┬──────┬──────┬──────┬──────┐
│ Esc  │ Mute │ Vol- │ Vol+ │ Caps │     │ Home │ PgDn │ PgUp │ End  │ Del  │
├──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┤
│Shift │ Ctrl │ Opt  │ Cmd  │      │     │  ←   │  ↓   │  ↑   │  →   │Enter │
├──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┤
│      │      │      │      │      │     │      │      │      │      │      │
└──────┴──────┴──────┴──────┴──────┘     └──────┴──────┴──────┴──────┴──────┘
              ┌──────┬──────┐            ┌──────┬──────┐
              │[HOLD]│Click │            │Enter │ Tab  │
              └──────┼──────┤            └──────┴──────┘
                     │ Esc  │
                     └──────┘
```

- Arrows are on H J K L, as in vim. The key above each one goes further the same way: Home, Page Down,
  Page Up, End.
- The trackball scrolls while this is held.
- `Caps` is Caps Lock, on T.
- Space is Tab here. With Cmd (F) held as well, it switches apps.
- The left home row holds Shift, Ctrl, Opt and Cmd, so Cmd + arrow and Shift + Opt + arrow are easy.

## NUM (hold Esc, left thumb)

```text
┌──────┬──────┬──────┬──────┬──────┐     ┌──────┬──────┬──────┬──────┬──────┐
│      │      │      │      │      │     │  /   │  7   │  8   │  9   │  *   │
├──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┤
│Shift │ Ctrl │RC/Opt│Cl/Cmd│      │     │  -   │  4   │  5   │  6   │  +   │
├──────┼──────┼──────┼──────┼──────┤     ├──────┼──────┼──────┼──────┼──────┤
│      │      │      │      │      │     │  .   │  1   │  2   │  3   │  =   │
└──────┴──────┴──────┴──────┴──────┘     └──────┴──────┴──────┴──────┴──────┘
              ┌──────┬──────┐            ┌──────┬──────┐
              │ Bksp │Click │            │Enter │  0   │
              └──────┼──────┤            └──────┴──────┘
                     │[HOLD]│
                     └──────┘
```

- The right hand is a number pad, with 0 on the right thumb and `/ * - + . =` around the digits.
- The trackball moves the pointer at half speed while this is held. Tap F to click, D to right-click.
- `RC/Opt`, `Cl/Cmd`: tap for the mouse button, hold for the modifier. With `Shift` and `Ctrl` that puts all four
  modifiers where they are on the base layer, so Cmd + 7 is hold F, press U. Drag with the `Click` thumb key.

## Bluetooth (hold Backspace and Esc together, left thumb)

- H, J, K, L and `;` pick paired computer 1 to 5.
- `/` erases the pairing for the computer in use.
- If the keyboard shows as connected but nothing types and the pointer won't move, it is on another computer's
  slot. Pick slot 1 again.

## Setting up the custom board

The board files here are still the 4x6 Charybdis ones, with the number row, outer columns and three thumb
keys set to `&none`.
The new board needs its own: controller, key wiring and trackball sensor. The layers above carry over as they are.

A standard Charybdis Nano also has 35 keys, but its three left thumb keys are in a row.

## Changing it

The keymap is [`config/charybdis.keymap`](config/charybdis.keymap). Pushing a change builds new firmware in
GitHub Actions, which then has to be installed. Keymap changes go on the right half, which handles the keys
for both.
