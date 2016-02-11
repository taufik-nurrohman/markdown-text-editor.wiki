Plugin Requirements
-------------------

 - [This](https://github.com/tovic/simple-text-editor-library "Simple Text Editor Library") text editor library
 - Icon fonts from [Font Awesome](https://fortawesome.github.io/Font-Awesome/icons "Font Awesome Icons")

Basic Usage
-----------

Put icon fonts and CSS files in the `<head>`:

~~~ .html
<link href="css/font-awesome.css" rel="stylesheet">
<link href="css/style.css" rel="stylesheet">
~~~

Create a `<textarea>` element in the body:

~~~ .html
<textarea></textarea>
~~~

Put editor and **MTE** plugin after the `<textarea>` element then execute the plugin:

~~~ .html
<script src="js/editor.min.js"></script>
<script src="js/mte.min.js"></script>
<script>
var myEditor = new MTE(document.getElementsByTagName('textarea')[0]);
</script>
~~~

Options
-------

Read more on the [Wiki Pages](https://github.com/tovic/markdown-text-editor/wiki)

Playground
----------

Play around with these demo pages on **CodePen**:

 - [Basic Usage](http://codepen.io/tovic/pen/NPzzzp)
 - [Advanced Examples](http://codepen.io/tovic/pen/OPEEwR?editors=001)