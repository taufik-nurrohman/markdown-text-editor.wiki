``` .javascript
var myEditor = new MTE(elem, {
    // Options goes here...
});
```

| Option | Usage | Example |
| ------ | ----- | ------- |
| `tabSize` | Used to determine the tab size when user presses the **Tab** key. | `tabSize: '\t'`
| `toolbar` | If `false`, then the toolbar will not be inserted, but the basic functions such as automatic tabulation and auto-close feature will still work. | `toolbar: true` |
| `toolbarClass` | Used to determine the HTML class of toolbar. | `toolbarClass: 'editor-toolbar'` |
| `toolbarPosition` | Set as `"before"` to place the toolbar before textarea element, or `"after"` to place the toolbar after textarea element. | `toolbarPosition: "before"` |
| `appendModalTo` | Option to insert the modal markup in another element. Default will appended in `document.body` | `appendModalTo: document.body` |
| `buttons` | Some options to determine button labels in modal. | `buttons: { OK: 'Oke', CANCEL: 'Cancel' }` |
| `prompt` | Some options to determine labels and default value in modal. | `prompt: { linkTitle: 'link text' }` |
| `placeholder` | Some options to determine placeholder in text results. | `placeholder: { listOL: 'Ordered list.' }` |
| `keydown` | Custom function that will be executed on every `keydown` event in textarea. | |
| `click` | Custom function that will be executed on every `click` at toolbar buttons. | |
| `ready` | Custom function that will be executed on plugin first initiation. | |

``` .javascript
var myEditor = new MTE(elem, {
    tabSize: '    ',
    toolbar: true,
    toolbarClass: 'editor-toolbar',
    toolbarPosition: "before", // "before" or "after" textarea?
    appendModalTo: document.body,
    iconClassPrefix: 'fa fa-', // For `<i class="fa fa-ICON_NAME"></i>`
    buttons: {
        OK: 'OK',
        YES: 'Yes',
        NO: 'No',
        CANCEL: 'Cancel'
    },
    prompt: {
        linkTitle: 'Your link title goes here...',
        linkTitle_title: 'Link title:',
        linkURL: 'http://',
        linkURL_title: 'Link URL:',
        imageURL: 'http://',
        imageURL_title: 'Image URL:',
    },
    placeholder: {
        headingText: 'Your Heading Text Goes Here',
        linkText: 'Your link text goes here...',
        imageAlt: 'Image',
        listUL: 'List Item',
        listOL: 'List Item'
    },
    keydown: function() {},
    click: function() {},
    ready: function() {}
});
```