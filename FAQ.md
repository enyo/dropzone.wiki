This FAQ is a work in progress. Please bear with me.

* * *

> I get the error "Dropzone already attached." when creating the Dropzone.

This is most likely due to the **autoDiscover** feature of Dropzone.

When Dropzone starts, it scans the whole document, and looks for elements with the `dropzone` class. It then creates an instance of Dropzone for every element found. If you, later on, create a Dropzone instance yourself, you'll create a second Dropzone which causes this error.

So you can either:

1. Turn off autoDiscover globally like this: `Dropzone.autoDiscover = false;`, or
2. Turn off autoDiscover of specific elements like this: `Dropzone.options.myAwesomeDropzone = false;`


* * *

> I want to display additional information after a file uploaded.

To use the information sent back from the server, use the `success` event, like this:

```js
Dropzone.options.myDropzone = {
  init: function() {
    this.on("success", function(file, responseText) {
      // Handle the responseText here. For example, add the text to the preview element:
      file.previewTemplate.appendChild(document.createTextNode(responseText));
    });
  }
};
```