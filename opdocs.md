# Documentation

## class *Playlist*
Defines a playlist

### *Variables*
uid : str
last_tracks : list
songs : list
shuffle : bool
name : string
image_url : string

### add_song(song_id : str) -> None
Adds a song to the playlist

### remove_song(song_id : str) -> None
Removes a song from the playlist

### set_index(index : int) -> None
Sets the index of the song played. You should not need to use this often, use it when you need to set _index

### set_guaranteed_next(index : int) -> None
Guarantees next song played is that index

### save() -> None
Saves the playlist in storage

### save_as_m3u(path : str) -> None
Saves the playlist as a .m3u file

### request_next_track() -> str
Returns the uid of the next song to play

### request_last_track() -> str
Returns the uid of the last song played

### delete()
Deletes this playlist and removes it from storage


### @classmethod load(uid : str) -> Playlist
Loads a playlist from storage

### @classmethod create_playlist(name : str, image_url : str, songs : list, shuffle : bool) -> Playlist
Creates a new playlist with those parameters

### @classmethod retrieve_playlists(force_no_cache=False) -> list
Returns a list of all playlists. `force_no_cache` forces it to use disk to find playlists

### @classmethod retrieve_quick_data(uid : string) -> (str, str)
Returns a tuple of the image url of a playlist and its title (used for Playlist cards)

## class *OSPlayer*
Makes calls to system APIs to play songs. Note that there are OS specific versions of both of these, however they will not be in this documentation

### Variables
player : depends
title : str
artist : str
album : str
duration : float
artwork_path : str
uid : str
playing_song : bool
playlist : Playlist
paused : bool

### play(song_or_playlist) -> None
Input a STRING of the song_uid or a Playlist object of a playlist to play it

### play_song(song_id : str) -> None
Plays a song with uid song_id

### toggle_play_pause() -> None
Toggles the paused state of the player

### seek(time : float) -> None
Sets the current time of the player to time

### skip_forward(time : float) -> None
Skip forward `time` seconds

### skip_backward(time : float) -> None
Skip backward `time` seconds

### next_track() -> None
Plays the next track (in a Playlist)

### previous_track() -> None
Plays the last track (in a Playlist)

### stop() -> None
Stops playback

## class *MainGui*
This is the central QWidget for the entire app.
### Variables
myLayout : QVBoxLayout
globalUpdater : GlobalUpdater
leftMenu : LeftMenu
center : CenterScrollArea
rightMenu : RightMenu
splitter : QSplitter

### update_subs() -> None
Updates leftMenu, center, and rightMenu to make them check for their updates

## class *GlobalUpdater*
This holds check flags for other classes to know if they should update
### Variables
SONG_MENU : int
PLAYLIST_MENU : int
CENTER_MENU : int
flag : int
playlist_uid : string

## update(flag : int) -> None
Sets the `flag` (SONG_MENU, PLAYLIST_MENU, CENTER_MENU) to true

## check(flag : int) -> bool
Checks if `flag` is active

## check_and_unset(flag : int) -> bool
Checks if `flag` is active, and if it is, unactivate it

# Statics (all methods are class methods)
## Songs
### retrieve_songs(alphabet=True, force_no_cache=False) -> list
Find all songs added. alphabet returns the list in alphabetical order. force_no_cache forces reload from disk.

### make_song(song_name, artist, album, image_url, audio_url) -> None
Makes a song in storage given parameters

### make_uid() -> str
Make compatible uid for songs, playlists, plugins, and anything else

### edit_song(uid, song_name, artist, album, image_url, audio_url)
Edit song with uid using given parameters

### load_song_data(uid) -> (str, str, str, str, str)
Returns a tuple of that song's data in order of: image_url, audio_url, title, artist, album

### delete_song(uid) -> None
Deletes song from storage

## FileHandler
### Variables
_app_support_path : str
AUDIOS : str
SONG_DATA : str
PLAYLIST_DATA : str
PLUGINS : str

### check_folder() -> None
Checks that all folders have been created

# Remaining GUI files
The remaining GUI files aren't here yet, but you can look at the correct commit to see the files directly and use the comments to edit those GUI elements.

0.1 - [565d002](https://github.com/Frankanator8/openmusic/commit/565d0028b61b3eaca1c67e15359d85476e597b95)



