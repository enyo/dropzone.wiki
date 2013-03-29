At the moment there isn't a single event to do that, but you can listen to the `complete` event, which fires every time a file completed uploading, and see if there are still files in the queue or being processed.

```js
Dropzone.options.myDrop = {
  init: function() {
    this.on("complete", function() {
      if (this.filesQueue.length == 0 and this.filesProcessing.length == 0) {
        // File finished uploading, and there aren't any left in the queue.
      }
    });
  }
};
```