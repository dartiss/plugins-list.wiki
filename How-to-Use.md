To get a list of the plugins that are installed and activated in your website, insert the following into any post or page:

`<ul>[plugins_list]</ul>`

You can customise the output specifying the `format` argument and a number of pre-defined `tags`. Here's an example:

`[plugins_list format="#LinkedTitle# - #LinkedAuthor#</br>"]`

The tags are: `#Title#`, `#PluginURI#`, `#Author#"` ,`#AuthorURI#`, `#Version#`, `#Description#`, `#LinkedTitle#`, `#LinkedAuthor#`.

If you want to list also the plug-ins you have installed but are not using, here's the formula:

`<ul>[plugins_list show_inactive=true]</ul>`

The plugins list can be freely styled with css, just place any *class* or *id* attribute on the `format` string, or on the elements surrounding it.

By default links will be followed but you can make these "nofollow" by simply adding the parameter of `nofollow=true`. For example...

`<ul>[plugins_list nofollow=true]</ul>`

You can also specify the link target too. For example...

`<ul>[plugins_list target="_blank"]</ul>`