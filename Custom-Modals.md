### Alert

``` .javascript
myEditor.button('test', {
    title: 'Test Alert',
    click: function(e, editor) {
        editor.alert('Test Title', 'Test message.', function() {
            alert('Test callback!');
        });
    }
});
```

### Confirm

``` .javascript
myEditor.button('test', {
    title: 'Test Confirm',
    click: function(e, editor) {
        editor.confirm('Test Title', 'Test message.', {
            OK: function() {
                alert('Test OK!');
            },
            CANCEL: function() {
                alert('Test Cancel!');
            }
        });
    }
});
```

### Prompt

``` .javascript
// editor.confirm(promptTitle, defaultValue, isRequired, callback);
myEditor.button('test', {
    title: 'Test Prompt',
    click: function(e, editor) {
        editor.confirm('Test Title', 'Test default value.', true, function(value) {
            alert(value);
        });
    }
});
```

### Close the Modal

``` .javascript
// `true` = restore the selection after close.
// `false` / `undefined` = do nothing.
editor.close(true);
```