# Welcome to the 4chan-media-crawler wiki!


# To Start:
To use this script, in it's current state, you must be on the board you wish to process and inject/execute the code.


# To Execute:

##  Processing All Threads:

###   `boards.populate();`

This will 'populate' the array `boards.list` with links of all thread links found on the page. This array's items can be freely added to and removed at any time- when a link is processed it is removed from the list.

###   `boards.crawl.all(...);`

This starts the processing of all links within the list, storing all results in `results` under their respective media type.
### Parameters:
```typescript
// Indicates whether the user wants logging of the crawlers actions/progress, default is `false`.
logging: Boolean = false
```


***

##  Processing A Single Thread

###   `boards.crawl.single(...);`

This will only process a single link, one in which the user provides directly.

### Parameters:
```typescript
// Url of the thread to process.
url: String
// Function callback after the processing has completed, default is null.
callback: Function = null
// Indicates whether the user wants logging of the crawlers actions/progress, default is `false`.
logging: String = false
```

# Return Results

## After Execution
The process will automatically return the results objects containing the arrays of links, unless a user-defined callback has been passed; Then, in such case the user will have to do that how they wish:

`console.log( results );`

Prints object to console

Otherwise the user can only print/store/process a single list of a certain media type:

```typescript
const results =
{
    'pic' : [ ... ],
    'gif' : [ ... ],
    'webm': [ ... ]
}

// 'png' &'jpg' links
console.log( results[ 'pic' ] );
// 'gif' links
console.log( results[ 'gif' ] );
// 'webm' links
console.log( results[ 'webm' ] );
```

# End
Andddd you're done, congrats.