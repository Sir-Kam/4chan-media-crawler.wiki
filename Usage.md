# Welcome to the 4chan-media-crawler wiki!


# To Start:
To use this script, in it's current state, you must be on the board you wish to process and inject /execute the code.


# To Execute:

## Processing All Threads:

### `boards.populate();`

This will 'populate' the array `boards.list` with links of all thread links found on the page. This array's items can be freely added to and removed at any time- when a link is processed it is removed from the list.

### `boards.crawl.all(...);`

This starts the processing of all links within the list, storing all results in `results` under their respective media type.
### Parameters:
`logging: boolean = false`



## Processing A Single Thread

### `boards.crawl.single(...);`

# End