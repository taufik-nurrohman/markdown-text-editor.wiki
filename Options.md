``` .javascript
var myEditor = new MTE(elem, {
    // Options goes here...
});
```

| Option | Usage | Example |
| ------ | ----- | ------- |
| `tabSize` | Used to determine the tab size when user presses the **Tab** key. | `tabSize: '\t'` |
| `toolbar` | If `false`, then the toolbar will not be inserted, but the basic functions such as automatic tabulation and auto-close feature will still work. | `toolbar: true` |
| `shortcut` | Used to enable the default text editor shortcut such as `Ctrl + B`. | `shortcut: true` |
| `toolbarClass` | Used to determine the HTML class of the toolbar. | `toolbarClass: 'editor-toolbar clearfix'` |
| `toolbarPosition` | Set as `"before"` to place the toolbar before textarea element, or `"after"` to place the toolbar after textarea element. | `toolbarPosition: "before"` |
| `iconClassPrefix` | Class prefixes for the toolbar buttons | `fa fa-` |
| `buttons` | Some options to determine the button labels in toolbars and modals. | `buttons: { ok: 'Oke', cancel: 'Cancel' }` |
| `prompt` | Some options to determine the labels and default value in modal. | `prompt: { link_title: 'link text' }` |
| `placeholder` | Some options to determine the placeholder in text results. | `placeholder: { list_ol_text: 'Ordered List' }` |
| `keydown` | Custom function that will be triggered on every `keydown` event in textarea. | |
| `click` | Custom function that will be triggered on every `click` event on toolbar buttons. | |
| `ready` | Custom function that will be triggered on plugin first initiation. | |

``` .javascript
var myEditor = new MTE(elem, {
    tabSize: '    ',
    toolbar: true,
    shortcut: false,
    toolbarClass: 'editor-toolbar',
    toolbarPosition: "before", // before or after `<textarea>` ?
    iconClassPrefix: 'fa fa-', // for `<i class="fa fa-ICON_NAME"></i>`
    buttons: {
        ok: 'OK',
        yes: 'Yes',
        no: 'No',
        cancel: 'Cancel',
        open: 'Open',
        close: 'Close',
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
    prompt: {
        link_title: 'link title goes here...',
        link_title_title: 'Link Title',
        link_url: 'http://',
        link_url_title: 'Link URL',
        image_url: 'http://',
        image_url_title: 'Image URL',
    },
    placeholder: {
        heading_text: 'Heading',
        link_text: 'link text',
        list_ul_text: 'List Item',
        list_ol_text: 'List Item',
        image_alt: 'Image'
    },
    keydown: function() {},
    click: function() {},
    ready: function() {}
});
```