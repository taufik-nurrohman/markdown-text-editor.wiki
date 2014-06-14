### Alert

``` .javascript
myEditor.button('test', {
    title: 'Test Alert',
    click: function(e, base) {
        base.alert('Test Title', 'Test message.', function() {
            alert('Test callback!');
        });
    }
});
```

### Confirm

``` .javascript
myEditor.button('test', {
    title: 'Test Confirm',
    click: function(e, base) {
        base.confirm('Test Title', 'Test message.', {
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
// base.prompt(promptTitle, defaultValue, isRequired, callback);
myEditor.button('test', {
    title: 'Test Prompt',
    click: function(e, base) {
        base.prompt('Test Title', 'Test default value.', true, function(value) {
            alert(value);
        });
    }
});
```

### Close the Modal

``` .javascript
// `true` = restore the selection after closed.
// `false` / `undefined` = do nothing.
base.close(true);
```