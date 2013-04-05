If you need to change the URL dropzone posts to dynamically for each file, you can use the `processingfile` event and change the `options.url`.


Example:

```html
<form id="my-dropzone" action="/some-url" class="dropzone"></form>
<script>
Dropzone.options.myDropzone = {
  init: function() {
    this.on("processingfile", function(file) {
      this.options.url = "/some-other-url";
    });
  }
};
</script>
```
