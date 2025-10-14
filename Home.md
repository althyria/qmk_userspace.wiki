Welcome to the Wiki.

## Layout

**[Canary](https://github.com/Apsu/Canary)**<br>
Community-designed keyboard layout with over 55% rolling trigrams for a flowy typing experience. Emphasizes reduced same-finger bigrams and balanced hand usage. We use the standard Canary layout without modifications.

## Features

**[Autocorrect](Autocorrect)**<br>
Automatically fixes 400+ common typing mistakes in real-time

**[Combos](Combos)**<br>
Press multiple keys simultaneously for numbers, symbols, and shortcuts

**[Repeat and Magic Key](Repeat-and-Magic-Key)**<br>
Advanced repeat key implementation with intelligent context-aware completions

## Layers

**[Colemak Extend](https://colemakmods.github.io/ergonomic-mods/extend.html)** | **[DreymaR](https://dreymar.colemak.org/layers-extend.html)** | **[Seniply](https://stevep99.github.io/seniply/)**<br>
Our NAV and NUM layers are inspired by Colemak Extend, a navigation and editing layer concept that keeps frequently-used keys accessible from home position. Extend layers provide cursor movement, text editing shortcuts, and number access without reaching for dedicated keys. Our implementation adapts these principles for a split 34-key layout with application-specific modifier positioning.

**[Symbol Layer](Symbol-Layer)**<br>
Custom symbol layer optimized for programming with bracket rolls and logical operator placement

## Home Row Mods

**[Precondition's Guide](https://precondition.github.io/home-row-mods)**<br>
Modifier keys (Alt, Shift, GUI, Ctrl) placed on the home row as dual-function keys. Tap for letter, hold for modifier. Reduces finger movement and strain by eliminating reaches to traditional modifier positions.

### Our Positioning Rationale

Each modifier is positioned based on its primary application:

| Modifier  | Application | Purpose                              |
|-----------|-------------|--------------------------------------|
| **GUI**   | XMonad      | Workspace switching, window management |
| **Alt**   | WezTerm     | Tab navigation, pane control         |
| **Ctrl**  | Neovim      | Text manipulation, commands          |
| **Shift** | -           | Chording with other modifiers        |

The NAV and NUM layers duplicate these modifiers on the opposite hand. This creates powerful home row chords: hold a modifier on one hand while accessing navigation keys or numbers on the other. For example, GUI+arrow keys manages XMonad windows, Alt+numbers switches WezTerm tabs, and Ctrl+navigation executes Neovim motions - all without moving from home position.