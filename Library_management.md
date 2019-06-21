# Library management

## Import process
Import is very simple and isolated task from sync process. It should allow user to pick new files to import, copy them into filesystem and spin up sync process that will pick up the changes.

1. open file picker
1. continue if user selected some files; exit otherwise
1. create `_import` directory in library
1. copy files selected by the user to the `_import`
1. run preflight and sync

## Sync
Preflight is fast and constantly running in background (or running at some interval). It's used to detect changes in the (filesystem) library. Preflight resolves with list of files that need to be processed.

Processing is the resource heavy task. User should be notified that it is running and what is it's progress. Processing should only run when preflight is finished and detectes that there is work to be done.

### Preflight
Resolves with list of files that are:
- not in their correct location
  - especially files in `_import` directory
- don't have generated thumbnail

### Processing
Works on files returned by preflight.

While iterating over list of files:
1. create directory structure (if needed)
1. move file into its correct location
1. generate thumbnail
1. process full Exif data
1. add item to database

When all files are processed do the cleanup:
- remove `_import` directory if it exists

## Consistency checker
This is another resource heavy process. It should probably spin up in separate thread after application start. It should check for:
- missing files
- files that changed their location within library directory
- metadata from database that is not in line with file's Exif data
