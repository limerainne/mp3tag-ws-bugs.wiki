
## Script overview
Mostly, you will describe **three** sections below to implement a tag source of the service you want to use.

1. **Script properties**    
This section contains,
   - Name
   - Search/album URLs to fetch the information
   - Character encoding of the HTML/JSON document to be fetched

2. **`ParserScriptIndex`** (optional)    
Script to parse a search result from search index URL with search keyword (as name suggests).
   * If you want to fetch album information (or call `ParserScriptAlbum`) directly without `ParserScriptIndex`,
      - Do not define the `IndexURL` property
      - In this case, search keyword (`SearchBy`) will be appended after `AlbumUrl` when fecthing an album information.

3. **`ParserScriptAlbum`**  
Script to parse a fetched result from album information URL (as name suggests).


## `Properties` in script properties
* Wrap the property name with brackets (`[ ]`)

|Property      |Description       |
|--------------|------------------|
|Name*         |(as name suggests)|
|BasedOn       |Just for reference, not effective in functioning|
|IndexUrl      |Url to fetch the search result. '%s' will be replaced with 'SearchBy' formatted string|
|AlbumUrl*     |Url to fetch the album information. The appended string will be differ, see below.|
|WordSeparator*|In query request, whitespaces in the generated url will be replaced with this value. e.g. `+`|
|IndexFormat*  |"\|" separated format for each record in `ParserScriptIndex` result. Please follow defined format in `ParserScriptIndex`.|
|SearchBy      |Formatted string to be used as '%s' in "IndexUrl", e.g. "%title%"|
|Encoding      |One of {`url-utf-8`, '', '', ''}|
|UserAgent     |`0` or `(undefined)` -> "Mozilla/5.0 (compatible)", `1` -> "Mp3tag/\<version\>"|
|(*: required) ||

### About `AlbumUrl`

TODO

### Example 1
```
[Name]=Bugs / Search for track title
[BasedOn]=https://music.bugs.co.kr
[IndexUrl]=https://m.bugs.co.kr/search/track?q=%s
[AlbumUrl]=https://music.bugs.co.kr/album/
[WordSeparator]=+
[IndexFormat]=%_url%|%_preview%|%title%|%artist%
[SearchBy]=%title%
[Encoding]=url-utf-8
```

### Example 2 without `ParserScriptIndex`
```
[Name]=Bugs / Track ID to lyric
[BasedOn]=https://music.bugs.co.kr
[AlbumUrl]=https://music.bugs.co.kr/track/
[WordSeparator]=+
[SearchBy]=%BugsTrackId%
[Encoding]=utf-8
```

## Pitfall

* The keyword **`endif`** must be in lower case! [ref](https://community.mp3tag.de/t/script-stops-when-if-branch-on-negativ-condition/13581/5)
* In Windows, **newline** should be **`CR+LF` (`\r\n`)**, not just `LF` (`\n`)
* If you want to **show multiple tracks** from `ParserScriptAlbum`, make sure the last `SayOutput` says **multiple** items   
  (e.g. `Now,We|Cameo|Aya|...`, rather than single one `Now,We` or empty one ``)
