** This tip is based on jQuery but can easily be adapted to the library of your choice **

```html
<form id="myDropzone" class="dropzone">
<input type="hidden" name="albumID" value="1" /> <!-- this just shows how you can submit hidden form values -->
</form>

<button id="btnClearDropzone">Clear Dropzone</button>

<script language="javascript">

$(document).ready(function() {

    Dropzone.options.myDropzone = {
        url: 'dropzoneUploadProcessing.php', 
        paramName: "file", // The name that will be used to transfer the file
        maxFilesize: 2 // MB
    };

    $('#btnClearDropzone').click(function() {
        var myDropzone = Dropzone.forElement("#myDropzone");
        $numOfFiles = myDropzone.files.length;
        for (var i = $numOfFiles - 1; i >= 0; i--) {
            myDropzone.removeFile(myDropzone.files[i]);
        }
```html
        this.element.appendChild(createElement("<div class=\"default message\"><span>" + this.options.dictDefaultMessage + "</span></div>"));  <!-- show default message in dropzone -->
```
    });
});

</script>
```