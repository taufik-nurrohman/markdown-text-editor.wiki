![custom-modal](https://cloud.githubusercontent.com/assets/1669261/6425901/f0b73f38-bf71-11e4-8c33-1930d74d489a.png)

### Alert

~~~ .javascript
// base.alert(title, message, callback, offset);
myEditor.button('test', {
    title: 'Test Alert',
    click: function(e, base) {
        base.alert('Test Title', 'Test message.', function() {
            alert('Test callback!');
        });
    }
});
~~~

### Confirm

~~~ .javascript
// base.confirm(title, message, {OK: callback, CANCEL: callback}, offset);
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
~~~

### Prompt

~~~ .javascript
// base.prompt(title, default_value, is_required, callback, offset);
myEditor.button('test', {
    title: 'Test Prompt',
    click: function(e, base) {
        base.prompt('Test Title', 'Test default value.', true, function(value) {
            alert(value);
        });
    }
});
~~~

### Very Custom

~~~ .javascript
// base.modal(kind, function(overlay, modal, header, content, footer) { ... }, offset);
myEditor.button('test', {
    title: 'Such Test Modal Custom Very',
    click: function(e, base) {
        base.modal('very', function(overlay, modal, header, content, footer) {
            var btn = document.createElement('button');
                btn.innerHTML = 'WOW';
                btn.onclick = function() {
                    alert('Saved!');
                    base.close(true);
                    return false;
                };
            header.innerHTML = 'WOW'; // Header
            content.innerHTML = 'Wow.'; // Content
            footer.appendChild(btn); // Footer
        });
    }
});
~~~

#### CSS Selector

~~~ .css
/* Default */
.custom-modal {}
.custom-modal-header {}
.custom-modal-content {}
.custom-modal-footer {}
.custom-modal-overlay {}

/* Custom */
.custom-modal-very {}
.custom-modal-very-header {}
.custom-modal-very-content {}
.custom-modal-very-footer {}
.custom-modal-very-overlay {}
~~~

### Close the Modal

~~~ .javascript
// `true` = restore the selection after close.
// `false` / `undefined` = do nothing.
base.close(true);
~~~

### Custom Offset

~~~ .javascript
base.alert('Wow', 'wow.', function() { ... }, {
    top: 40,
    left: 80
});
~~~