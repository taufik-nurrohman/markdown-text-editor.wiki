**Recommended external plugin:**

 - https://github.com/tanakahisateru/js-markdown-extra :+1:
 - http://softwaremaniacs.org/playground/showdown-highlight

~~~ .javascript
(function() {

    var textarea = document.querySelector('#editor-area'),
        preview = document.querySelector('#editor-preview');

    var myEditor = new MTE(textarea, {
        update: function() {
            var toHTML = Markdown(textarea.value);
            preview.innerHTML = toHTML.replace(/<table>/gi, '<table border="1">');
        }
    });

})();
~~~