Creating a Toolbar Button
-------------------------

Custom buttons can be created through the `reference.button()` method:

``` .javascript
var myEditor = new MTE(elem, { ... });

myEditor.button('test', {
    title: 'Test Button',
    click: function() {
        alert('OK!');
    }
});
```

For example, you want to add a **Strike** button in the editor toolbar:

``` .javascript
myEditor.button('strikethrough', {
    title: 'Strike',
    click: function(e, base) {
        base.grip.wrap('~~', '~~');
    }
});
```

The code above will produce this HTML element:

``` .html
<a href="#strikethrough" title="Strike">
    <i class="fa fa-strikethrough"></i>
</a>
```

> **Note:** That `wrap()` method comes from the [library](https://github.com/tovic/simple-text-editor-library/wiki/Methods#wrap-selected-text-with-something "Simple Text Editor Library – Methods – Wrap Selected Text with Something"). You can use all functions that available in the library through `myEditor.grip.methodName()`
>
> There is also a new method called `toggle()` that has been added. This method created to make the `wrap()` method become toggle-able.

Button Position
---------------

Arrange your custom button position to another buttons by defining its `position`:

``` .javascript
myEditor.button('test', {
    title: 'Test Button',
    position: 4,
    click: function() {
        alert('OK!');
    }
});
```