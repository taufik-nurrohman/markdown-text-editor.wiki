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

### Very Custom

``` .javascript
myEditor.button('test', {
    title: 'Such Test Modal Custom Very',
    click: function(e, base) {
        base.modal('very', function(overlay, modal) {
            var btn = document.createElement('button');
                btn.innerHTML = 'Save';
                btn.onclick = function() {
                    alert('Saved!');
                    base.close(true);
                    return false;
                };
            modal.children[0].innerHTML = 'Test Title'; // Header
            modal.children[1].innerHTML = 'Test content.'; // Content
            modal.children[2].appendChild(btn); // Footer
        });
    }
});
```

#### CSS Selector

``` .css
.custom-modal-very {}
.custom-modal-very-header {}
.custom-modal-very-content {}
.custom-modal-very-action {}
```

### Close the Modal

``` .javascript
// `true` = restore the selection after closed.
// `false` / `undefined` = do nothing.
base.close(true);
```