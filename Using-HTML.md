If you wish to put HTML in your format then you can. However, this can cause havoc in the Visual editor and even causes extra characters to be passed into the output (rogue paragraph tags, for instance). I therefore highly recommend that, if you wish to add HTML, use { and } instead of < and > around your HTML tags - this plugin will correct this before output but it means the visual editor doesn't try and interpret the HTML.

For example...

`<ul>[plugins_list format="{li}#LinkedTitle# - #LinkedAuthor#{/li}"]</ul>`

The characters will be corrected upon output and you will get a lovely, bulleted, un-ordered list as output.