### Built–In

Shortcut | Description
-------- | -----------
`Tab` | Indent
`Shift + Tab` | Outdent from lists, tabs and blockquotes
`Ctrl + Z` | Undo
`Ctrl + Y` | Redo

The key combinations below is available only if you specify the `shortcut` option as `true`:

Shortcut | Description
-------- | -----------
`Ctrl + B` | Bold
`Ctrl + I` | Italic
`Ctrl + Q` | Blockquote
`Ctrl + H` | Heading
`Ctrl + L` | Add a link
`Ctrl + G` | Add an image
`Ctrl + R` | Insert horizontal rule
`Alt` | In some circumstances, pressing the `Alt` key will activate the hidden typographic features in this plugin.
`Alt + ←` | Creates a left arrow
`Alt + →` | Creates a right arrow
`Alt + ↑` | Creates an up arrow
`Alt + ↓` | Creates a down arrow
`Alt + Enter` | Creates a carriage return arrow

### Alt

The left column shows the character combinations that would be turned into multi&ndash;byte characters as showed on the right column when you press the `Alt` key. This applies when these characters are present before the caret or inside the text selection.

Before | After
------ | -----
`'` | ’
`"` | ”
`--` | –
`---` | —
`...` | …
`|` | ¦
`(c)` | ©
`(C)` | ©
`(p)` | ℗
`(P)` | ℗
`(sm)` | ℠
`(SM)` | ℠
`<space>sm` | ℠
`<space>SM` | ℠
`(tm)` | ™
`(TM)` | ™
`<space>tm` | ™
`<space>TM` | ™
`(r)` | ®
`(R)` | ®
`No.` | `№`
`-+` | ±
`+-` | ±
`x` | ×
`/` | ÷
`^` | °
`<` | ‹
`>` | ›
`<<` | «
`>>` | »
`<=` | ≤
`>=` | ≥
`!=` | ≠
`.` | ·

#### Special Cases

`∣` = caret.

Before | After
------ | -----
`'∣'` | `‘∣’`
`"∣"` | `“∣”`
`'Lorem ipsum dolor sit amet.∣'` | `‘Lorem ipsum dolor sit amet.∣’`
`"Lorem ipsum dolor sit amet.∣"` | `“Lorem ipsum dolor sit amet.∣”`
`<∣>` | `‹∣›`
`<<∣>>` | `«∣»`
`<Lorem ipsum dolor sit amet.∣>` | `‹Lorem ipsum dolor sit amet.∣›`
`<<Lorem ipsum dolor sit amet.∣>>` | `«Lorem ipsum dolor sit amet.∣»`
`(c∣)` | `©∣`
`(C∣)` | `©∣`
`(p∣)` | `℗∣`
`(P∣)` | `℗∣`
`(sm∣)` | `℠∣`
`(SM∣)` | `℠∣`
`(tm∣)` | `™∣`
`(TM∣)` | `™∣`
`(r∣)` | `®∣`
`(R∣)` | `®∣`

### Creating Your Own Shortcut

~~~ .javascript
// `ctrl`, `shift`, `alt`, `tab`, `<key>`
myEditor.shortcut('ctrl+f', function() {
    alert('`CTRL + F` was pressed!');
});
~~~