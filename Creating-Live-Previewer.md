**Recommended external plugin:**
 - http://softwaremaniacs.org/playground/showdown-highlight
 - https://github.com/tanakahisateru/js-markdown-extra

``` .javascript
(function() {

    var textarea = document.querySelector('#editor-area'),
        preview = document.querySelector('#editor-preview');

    var myEditor = new MTE(textarea, {
        keydown: updatePreview,
        click: updatePreview,
        ready: updatePreview
    });

    function updatePreview() {
        var toHTML = Markdown(textarea.value);
        preview.innerHTML = toHTML.replace(/<table>/gi, '<table border="1">');
    }

})();
```