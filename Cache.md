By default your plugin list will be cached for 1 hour, ensuring that performance is impacted as little as possible. Use the parameter `cache` to change the number of hours. Set this to false to switch off caching.

For example...

`<ul>[plugins_list cache=24]</ul>`

This will cache for 24 hours. The following will switch the cache off...

`<ul>[plugins_list cache=false]</ul>`