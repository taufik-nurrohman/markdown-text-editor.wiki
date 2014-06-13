### Ready

``` .javascript
var myEditor = new MTE(elem, {
    ...
    ...
    ready: function(editor) {
        elem.style.display = "block";
        // editor.alert('Loaded!');
    }
});
```

### Keydown

`e` refer to the keyboard event and `editor` refer to `myEditor` results:

``` .javascript
var myEditor = new MTE(elem, {
    ...
    ...
    keydown: function(e, editor) {
        console.log('Key Code:' + e.keyCode);
        // editor.grip.wrap('**', '**');
        // editor.alert('OK!');
    }
});
```

### Click

``` .javascript
var myEditor = new MTE(elem, {
    ...
    ...
    click: function(e, editor, key) {
        console.log('Key Code: ' + e.keyCode + ', Clicked: ' + key);
        // editor.grip.updateHistory();
    }
});
```