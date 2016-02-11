### Ready

~~~ .javascript
var myEditor = new MTE(elem, {
    ...
    ...
    ready: function(editor) {
        elem.style.display = "block";
        // editor.alert('Loaded', 'Loaded!');
    }
});
~~~

### Keydown

`e` refers to the event and `editor` refers to `myEditor` results:

~~~ .javascript
var myEditor = new MTE(elem, {
    ...
    ...
    keydown: function(e, editor) {
        console.log('Key Code:' + e.keyCode);
        // editor.grip.wrap('**', '**');
        // editor.alert('OK!');
    }
});
~~~

### Click

`key` refers to the clicked button `#hash`.

~~~ .javascript
var myEditor = new MTE(elem, {
    ...
    ...
    click: function(e, editor, key) {
        console.log('Key Code: ' + e.keyCode + ', Clicked: ' + key);
        // editor.grip.updateHistory();
    }
});
~~~

### Cut

`selection` refers to the current `myEditor.grip.selection()` data.

~~~ .javascript
var myEditor = new MTE(elem, {
    ...
    ...
    cut: function(selection) {
        console.log(selection);
    }
});
~~~

### Copy

~~~ .javascript
var myEditor = new MTE(elem, {
    ...
    ...
    copy: function(selection) {
        console.log(selection);
    }
});
~~~

### Paste

~~~ .javascript
var myEditor = new MTE(elem, {
    ...
    ...
    paste: function(selection) {
        console.log(selection);
    }
});
~~~

### Update

Will be fired on every `<textarea>` content update.