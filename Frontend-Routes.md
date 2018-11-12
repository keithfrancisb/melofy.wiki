# Frontend Routes

My components are organized as follows:

* `Root`
  * `App`
    * `SideBar` (Navigation)
    * Main Content Component
    * `Footer` (Music Player)

The following routes, defined in `App`, will render components to the right of the `SideBar` and above the `Footer`:

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

### `Search`
* `/search/songs/:searchTag`
  * `SongIndex`
    * `SongIndexItem`
* `/search/artists/:searchTag`
  * `ArtistIndex`
    * `ArtistIndexItem`
* `/search/albums/:searchTag`
  * `AlbumIndex`
    * `AlbumIndexItem`
* `/search/playlists/:searchTag`
  * `PlaylistIndex`
    * `PlaylistIndexItem`

### `users`
* `/users/:userId`
  * `UserShow`
  * `PlaylistIndex`
    * `PlaylistIndexItem`
* `/user/:userId/playlists/:playlistId`
  * `PlaylistShow`
  * `SongIndex`
    * `SongIndexItem`

### `albums`
* `/albums/:albumId`
  * `AlbumShow`
  * `SongIndex`
    * `SongIndexItem`

### `artists`
* `/artists/:artistId`
  * `ArtistShow`
  * `AlbumIndex`
    * `AlbumIndexItem`
  * `SongIndex`
    * `SongIndexItem`
* `/artists/:artistId/about`
  * `ArtistInfoShow`

### `Collection`
* `/collection/...`
  * `CollectionNavShow`
* `/collection/playlists`
  * `PlaylistIndex`
    * `PlaylistIndexItem`
* `/collection/playlists/new`
  * `PlaylistForm`
* `/collection/tracks`
  * `SongIndex`
    * `SongIndexItem`
* `/collection/albums`
  * `AlbumIndex`
    * `AlbumIndexItem`
* `/collection/artists`
  * `ArtistIndex`
    * `ArtistIndexItem`
