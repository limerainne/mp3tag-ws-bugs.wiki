
## Script overview
Mostly, you will describe three sections below to implement a tag source of the service you chosen.

1. Script properties  
This section contains,
 - Name
 - Search/album URLs to fetch information
 - Character encoding of fetched HTML document

2. `ParserScriptIndex`    
Script to parse a search result from search index URL with search keyword (as name suggests).
 * We can skip keyword search then fetch album page directly by
    - Not defining `IndexURL`
    - In this case, search keyword(`SearchBy`) will be appended after `AlbumUrl` to fecth an album information.

3. `ParserScriptAlbum`  
Script to parse a search result from album information URL (as name suggests).
