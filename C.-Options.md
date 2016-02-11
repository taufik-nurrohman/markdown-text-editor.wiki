~~~ .javascript
var myEditor = new MTE(elem, {
    // Options goes here...
});
~~~

| Option | Usage | Example |
| ------ | ----- | ------- |
| `tabSize` | Used to determine the tab size when user presses the **Tab** key. | `tabSize: '\t'` |
| `toolbar` | If `false`, then the toolbar will not be inserted, but the basic functions such as automatic tabulation and auto-close feature will still works. | `toolbar: true` |
| `shortcut` | Used to enable the default text editor shortcut such as `CTRL + B`. | `shortcut: true` |
| `toolbarClass` | Used to determine the HTML classes of the toolbar. | `toolbarClass: 'editor-toolbar clearfix'` |
| `toolbarPosition` | Set as `"before"` to place the toolbar before textarea element, or `"after"` to place the toolbar after textarea element. | `toolbarPosition: "before"` |
| `toolbarIconClass` | Used to determine the HTML classes of the toolbar icon in buttons. | `fa fa-%s` |
| `toolbarButtonClass` | Used to determine the HTML classes of the toolbar buttons. | `editor-toolbar-button editor-toolbar-button-%s` |
| `toolbarSeparatorClass` | Used to determine the HTML classes of the toolbar separators. | `editor-toolbar-separator` |
| `STRONG` | Optional `<strong>` pattern | `**` or `__` |
| `EM` | Optional `<em>` pattern | `*` or `_` |
| `UL` | Optional `<ul>` pattern | `*` or `-` or `+` |
| `OL` | Optional `<ol>` pattern | `%d.` |
| `HR` | Optional `<hr>` pattern | `***` or `---` or `+++` or `* * *` or &hellip; |
| `PRE` | Optional `<pre><code/></pre>` pattern | `\s{4}` or `~~~\n%s\n~~~`
| `buttons` | Some options to determine the button labels in toolbars and modals. | `buttons: { ok: 'Oke', cancel: 'Cancel' }` |
| `prompts` | Some options to determine the labels and default value in modal. | `prompt: { link_title: 'link text' }` |
| `placeholders` | Some options to determine the placeholder in text results. | `placeholder: { list_ol_text: 'Ordered List' }` |
| `keydown` | Custom function that will be triggered on every `keydown` event in `<textarea>`. | |
| `click` | Custom function that will be triggered on every `click` event on toolbar buttons. | |
| `ready` | Custom function that will be triggered on plugin first initiation. | |
| `copy` | Custom function that will be triggered after user copied something inside the `<textarea>` | |
| `cut` | Custom function that will be triggered after user cut something inside the `<textarea>` | |
| `paste` | Custom function that will be triggered after user pasted something to the `<textarea>` | |
| etc. | etc. | etc. |

~~~ .javascript
var myEditor = new MTE(elem, {
    tabSize: '    ',
    toolbar: true,
    shortcut: false,
    ...
    ...
    actions: {
        ok: 'OK',
        cancel: 'Cancel',
        yes: 'Yes',
        no: 'No',
        open: 'Open',
        close: 'Close'
    },
    buttons: {
        bold: 'Bold',
        italic: 'Italic',
        code: 'Code',
        quote: 'Quote',
        heading: 'H1 \u2013 H6',
        link: 'Link',
        image: 'Image',
        ol: 'Ordered List',
        ul: 'Unordered List',
        rule: 'Horizontal Rule',
        undo: 'Undo',
        redo: 'Redo'
    },
    prompts: {
        link_title: 'link title goes here\u2026',
        link_title_title: 'Link Title',
        link_url: 'http://',
        link_url_title: 'Link URL',
        image_title: 'image title goes here\u2026',
        image_title_title: 'Image Title'
        image_url: 'http://',
        image_url_title: 'Image URL'
    },
    placeholders: {
        text: 'text goes here\u2026',
        heading_text: 'Heading',
        link_text: 'link text',
        list_ul_text: 'List Item',
        list_ol_text: 'List Item',
        image_alt: 'Image'
    },
    keydown: function() {},
    click: function() {},
    ready: function() {},
    copy: function() {},
    cut: function() {},
    paste: function() {}
});
~~~