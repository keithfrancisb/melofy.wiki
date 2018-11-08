```js
{
  entities: {
    songs: {
      1: {
        id: 1,
        name: "Spring Day",
        artistId: 78,
        albumId: 21,
        playlistIds: [2,34,8]
        description: "I like BTS. Kinda",
      },
      2: {
        id: 2,
        name: "Autumn Day",
        artist_id: 72,
        album_id: 29,
        playlist_ids: [2,4,8]
        description: "I like BTS. Kinda",
      },
      3: {
        id: 3,
        name: "Winter Day",
        artist_id: 18,
        album_id: 31,
        playlist_ids: [2,6,90],
        description: "I like BTS. Kinda",
      },
    },
    users: {
      11: {
        id: 11,
        first_name: "John",
        last_name: "Doe",
        email: "johnDoe@mail.com",
        playlistIds: [1, 3],
        followerIds: [1],
        followeeIds: [98,5,3,2,7,9,43]
        artistIds: [3,65,89,12,3,65]
      },
      25: {
        id: 25,
        first_name: "Jessica",
        last_name: "Doe",
        email: "jessicaDoe@mail.com",
        playlistIds: [1, 6],
        followerIds: [4,76,2,99],
        followeeIds: [9,7,56,3],
        artistIds: [3,65,29,32,3,69]
      },
    },
    artists: {
      87: {
        id: 87,
        name: "BTS",
        description: "Bad Timing Sir!",
        songIds: [1,2,3,4,5,6,44,8,9,10,32,89,6,43],
        albumIds: [2,5,67,5,87],
      },
      25: {
        id: 25,
        name: "GOASTT",
        description: "Ghost of a Saber Toothed Tiger",
        songIds: [99,5,34,7,98],
        albumIds: [9,78,43,1]
      },
    },
    albums: {
      2: {
        id: 2,
        name: "Demon Days",
        description: "",
        artistId: 4,
        songIds: [1,2,3,4,5,6,44,8,6,43],
      },
      6: {
        id: 6,
        name: "Pray for the Wicked",
        description: "",
        artistId: 3,
        songIds: [99,5,34,7,98],
      },
    },
    playlist: {
      878: {
        id: 878,
        name: "My Chill Playlist",
        description: "Chilllllll!!!!!!",
        songIds: [1,2,3,4,5,6,44,8,9,10,32,89,6,43],
      },
      25: {
        id: 8725
        name: "July 2023",
        description: "This is the future!!!! Yeah.",
        songIds: [3],
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}
```