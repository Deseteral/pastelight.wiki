# Library directory structure
Every media file from database has to be inside user specified _"library"_ directory. When user picks that directory the application should create (hidden) `.pastelight` directory inside it. If it exists the application should pick it up and load the database from it.

## Media file path
Every media file inside the library directory has to be in correct location with correct name.

### Directory structure scheme
```
<library>/<year>/<month>/<day>
```
where
- `year` is in four digit notation (so `1996` not `96`)
- `month` and `day` are numbers (with leading zero for values from 1 to 9)

### Filename scheme
```
<year>-<month>-<day>_<hour>-<minute>-<second><_optional_counter>.<file_extension>
```
where
- `year`, `month`, `day` are the same as in directory name
- `hour` is number from 00 to 23 (24h format, so 19:00 not 7pm)
- `hour`, `minute`, `second` are numbers with leading zero for values from 1 to 9
- `optional_couter` is for cases when there was more then one photo taken in the same second. When that is the case, first photo doesn't have a counter, and second one has `_1` suffix

### Example
Given two photos that were taken on June 21st 2019 18:13:37 the paths should look like that:
```
/2019/06/21/2019-06-21_18-13-37.jpeg
/2019/06/21/2019-06-21_18-13-37_1.jpeg
```

## Thumbnails
Every media file is required to have generated thumbnail. Thumbnails are stored inside `.pastelight/thumb` directory. The scheme for thumbnail path is:
```
/.pastelight/thumb/<year>-<month>-<day>/<filename>
```
where `filename` is the name of media file as it was specified in [Filename scheme](#Filename-scheme) section.
