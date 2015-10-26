# Use cases

## uc1 Create playlist

### Main scenario

1. User wants to create a new playlist.
2. System asks for playlist title.
3. User provides playlist title.
4. User submits.
5. System creates playlist.
5. System presents success message.

### Alternative scenario

1a. Playlist title is wrong

1. Playlist title is too long/too short/has invalid characters
2. System presents an error message.
3. Step 2 in main scenario. 

## uc2 - Show playlist

### pre-requirements
1. Playlist exists, uc1.

### Main scenario
1. User selects a playlist.
2. System presents all tracks in the playlist, and playlist info (title, number of tracks)

## uc3 - Delete playlist

### pre-requirements
1. Playlist is selected, uc2.

### Main scenario
1. User wants to delete a selected playlist. 
2. System deletes the playlist.

## uc4 - Add track to playlist

### pre-requirements
1. Playlist is selected, uc2.

### Main scenario
1. User wants to add a track to a playlist.
2. System asks for URL and title.
3. User proves URL and title.
4. System adds track to playlist.
5. System presents success message.

### Alternative scenario

1a. Track URL or title is wrong.

1. Track title is too long/too short/has invalid characters
2. System presents an error message.
3. Step 2 in main scenario. 

## Delete track from playlist

### Pre-requirements
1. Playlist is selected, uc2.

### Main scenario

1. User selects track to delete.
2. System deletes track.
3. System reloads playlist.
4. System presents a success message.

