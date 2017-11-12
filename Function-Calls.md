If you wish to get the plugin data via a PHP function call (for example, to integrate it into your theme or add to your own plugin) then the following can be used..

`<?php $list = get_plugins_list(  $format, $show_inactive, $cache, $nofollow, $target ); ?>`

None of the parameters are required and are as per the shortcode.

For getting the plugin numbers you can use the function...

`<?php $number = get_plugin_number( $inactive, $cache ); ?>`

Both function calls will return the appropriate text but not output it.