Add a tiny dropdown menu that appears below the clicked button with `myEditor.drop()` method.

~~~ .javascript
myEditor.button('caret-down', {
    title: 'Example Drop',
    click: function(e, base) {
        // Show a drop menu on button click
        base.drop('wow', function(node) {
            node.innerHTML = '<b>Hello!</b>';
            node.onclick = function() {
                base.close(true); // Remove the drop menu once you click on the drop HTML element
            };
        });
    }
});
~~~

Which will produce a toolbar button that will show this HTML markup once clicked:

~~~ .html
<div class="custom-drop custom-wow-drop">
  <b>Hello!</b>
</div>
~~~