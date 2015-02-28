![toolbar-separator](https://cloud.githubusercontent.com/assets/1669261/6425900/efe7ea08-bf71-11e4-9e42-d8499e337465.png)

Insert a toolbar separator.

### Method 1

~~~ .javascript
myEditor.separator({position: 3});
~~~

### Method 2

~~~ .javascript
myEditor.button('|', {position: 3});
~~~

Result:

~~~ .html
<span class="editor-toolbar-separator"></span>
~~~

### Custom Attributes

~~~ .javascript
myEditor.separator({
    position: 1,
    attr: {
        class: 'custom',
        style: 'border-color:red;'
    }
});
~~~

#### Concat to the Available Attributes

~~~ .javascript
myEditor.separator({
    position: 1,
    attr: {
        class: '+= custom'
    }
});
~~~