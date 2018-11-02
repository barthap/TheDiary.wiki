Here is everything, big and small changes I want to apply. The list is totally unordered.

#### My TODO list:
- ~~Extract Photo Details modal to external component~~, redux-independent details fetch _(like in Person page)_
- Finish Photo CRUD - add Update and Delete
- Add auto-scroll in Stories and load the story first, when accessing single story by URL, then load neighbour stories.
- Add stories load more next/previous (infinity fetch)
- Add Files and Documents resources
- Enable reference add/remove
- Add full text search to database and search page
- Add possibility to draw reference graph
- ~~Custom error boundaries~~ (AlertBox is OK for now)
- Make this wiki better ;) more and more details
- Modify storage service to handle multiple directories (files, photos, documents)
- Restructure DAO part - class/bean dependencies are now too complicated
- Add custom Insert/Update RowMappers to make DaoImpl simpler
- Improve list fetching of all entities - fetch only if needed
- Pagination in Files/Documents/Gallery/People
- Add date field to all entities, not only Story
- Make a Timeline view (FB-like)
- Refactor REST API - many custom endpoints and filters (pagination, date order, load more, search, timeline) - make it unique, some REST docs
- Write tests where TDD was broken :/
- Externalize configuration
- Optimize photo upload size (over 1MB are loading too slowly)
- Add multi user support
- Unify date format across all app _(Now all date variables are spread into SQLite text date, integer timestamp, String date (ISO),
Java.util.date, joda.Time, javascript Date())_