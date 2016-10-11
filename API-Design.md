# Browsing

The /browse endpoint returns a list of services.

    /browse

    /browse/library
    /browse/google
    /browse/amazon

The /browse/library endpoint returns a list of categories.

    /browse/library

    /browse/library/artists
    /browse/library/albums
    /browse/library/songs
    /browse/library/filenames  "File Names"
    /browse/library/genres

These endpoints can be filtered.

    /browse/library/albums?artist=Bob+Dylan
    /browse/library/albums?genre=Folk+Rock

The API also provides limiting and pagination.

    ?limit=100&page=2

# Searching

    /search?q=Bob&type=artist&service=google
    /search?q=Bob&type=artist

# Currently Playing

The API to fetch what is currently playing sits at the top-level right now. We need to adapt this to handle the concept of multiple zones.

    currentTrack

Also, we eventually want to use web socket eventing between the front-end and the back-end.