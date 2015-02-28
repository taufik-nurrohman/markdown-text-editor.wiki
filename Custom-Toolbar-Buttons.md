Creating a Toolbar Button
-------------------------

Custom buttons can be created through the `reference.button()` method:

~~~ .javascript
var myEditor = new MTE(elem, { ... });

myEditor.button('test', {
    title: 'Test Button',
    click: function() {
        alert('OK!');
    }
});
~~~

For example, you want to add a **Strike** button in the editor toolbar:

~~~ .javascript
myEditor.button('strikethrough', {
    title: 'Strike',
    click: function(e, base) {
        base.grip.wrap('~~', '~~');
    }
});
~~~

The code above will produce this HTML element:

~~~ .html
<a class="editor-toolbar-button editor-toolbar-button-strikethrough" href="#strikethrough" title="Strike" tabindex="-1">
    <i class="fa fa-strikethrough"></i>
</a>
~~~

What about custom classes?

#### Before:

~~~ .javascript
myEditor.button('test foo bar baz', {});
~~~

#### After:

~~~ .html
<a class="editor-toolbar-button editor-toolbar-button-test foo bar baz" href="#test:foo-bar-baz">
    <i class="fa fa-test foo bar baz"></i>
</a>
~~~

> **Note:** That `wrap()` method comes from the [library](https://github.com/tovic/simple-text-editor-library/wiki/Methods#wrap-selected-text-with-something "Simple Text Editor Library – Methods – Wrap Selected Text with Something"). You can use all functions that available in the library through `myEditor.grip.methodName()`
>
> There is also a new method called `toggle()` that has been added. This method created to make the `wrap()` method becomes toggle&ndash;able.

Button Position
---------------

Arrange your button position to another buttons by defining its `position`:

~~~ .javascript
myEditor.button('test', {
    title: 'Test Button',
    position: 4,
    click: function() {
        alert('OK!');
    }
});
~~~

**TIP:** Use negative number to arrange the button position from the back:

~~~ .javascript
// same as `position: 2` from the back
myEditor.button('test', {
    position: -2
});
~~~

Using Text Instead of Icons
---------------------------

Use the `text` option to replace the icon with your own text. You can also pass the base button hash to `%s` variable inside the text:

~~~ .javascript
myEditor.button('wow', {
    title: 'WOW!',
    text: '<i class="fa fa-%s"></i> Such Button',
    click: function(e, base) {
        base.alert('Much', 'Very button.');
    }
});
~~~

Remove Some Default Buttons
---------------------------

Set the toolbar button title you want to hide as `false`:

~~~ .javascript
// Hide `Undo` and `Redo` button(s)
var myEditor = new MTE(elem, {
    buttons: {
        undo: false,
        redo: false
    }
});
~~~

Fake Click Events
-----------------

Triggering toolbar buttons without `onclick` event can be done after plugin initiation. Before plugin initiation, all of your button fields only contains button titles like these:

~~~ .javascript
{
    tabSize: '    ',
    ...
    ...
    buttons: {
        bold: 'Bold',
        italic: 'Italic',
        underline: 'Underline',
        ...
        ...
    }
}
~~~

But, after initiation, all of your button fields value will be replaced by the attached data that you created via `myEditor.button('BUTTON_NAME')` like these:

~~~ .javascript
{
    tabSize: '    ',
    ...
    ...
    buttons: {
        bold: {
            title: 'Bold',
            click: function() { ... }
        },
        italic: {
            title: 'Italic',
            click: function() { ... }
        },
        underline: {
            title: 'Underline',
            click: function() { ... }
        },
        ...
        ...
    }
}
~~~

&hellip; which you can access the click function through `myEditor.grip.config.buttons.BUTTON_NAME.click()`. For example:

~~~ .html
<script>
var wow = new MTE(document.querySelector('textarea'));
</script>

<!-- you can now access the button `click` event via `wow.grip.config.buttons.SUCH.click()` -->
<button onclick="wow.grip.config.buttons.link.click();">Insert Link</button>
~~~