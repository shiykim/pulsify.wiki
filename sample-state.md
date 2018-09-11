 { 
  entities: {
    playlists: {
      1: {
        id: 1,
        title: "Mellow Morning",
        authorId: 11,
        imageUrl: 'https://i.scdn.co/image/924ed453c9e3b9cc5d0b2a9a3830b02f56e2a086', 
        songsId: [8,13]
      },
      2: {
        id: 2,
        body: "Songs to Sing in the Shower",
        authorId: 25,
        imageUrl: 'https://i.scdn.co/image/3b7e8199da16b8d83cd2323a3abd8b700248aea8'
        songsId: [2,18,21]
      },
    },
    album: {
      13: {
        id: 1,
        title: "AM",
        artistId: 11,
        releaseDate: 2013,
        genre: 'Indie Rock',
        imageUrl: 'http://ksassets.timeincuk.net/wp/uploads/sites/55/2013/09/2013ArcticMonkeys_Am_150713.jpg'
      }, 
     17: {
        id: 2,
        title: "Blonde",
        artistId: 3,
        releaseDate: 2016,
        genre: 'R&B',
        imageUrl: 'https://upload.wikimedia.org/wikipedia/en/thumb/a/a0/Blonde_-_Frank_Ocean.jpeg/220px-Blonde_-_Frank_Ocean.jpeg'
      }
    },
   songs: {
      2: {
        id: 1,
        title: "I Wanna Be Yours",
        albumId: 13,
        artistId: 4, 
        length: '3:04', 
        songUrl: '' ****
      }, 
     8: {
        id: 2,
        title: "Ivy",
        albumId: 17,
        artistId: 9, 
        length: '4:09', 
        songUrl: '' *****
      }
    },
    users: {
      11: {
        id: 11,
        username: "claire",
        authoredPlaylists: [1, 3],
        imgUrl: "https://image.flaticon.com/icons/svg/21/21104.svg"
      },
      25: {
        id: 25,
        username: "not_claire",
        authoredPlaylists: [2],
        imgUrl: "https://image.flaticon.com/icons/svg/21/21104.svg"
      }
    }
  },
  artists: {
      4: {
        id: 1,
        name: "Artic Monkeys",
        imageUrl: 'https://ichef.bbci.co.uk/images/ic/960x540/p069vkq9.jpg',
        albumsId: [13, 25]
      }, 
      9: {
        id: 1,
        body: "Frank Ocean",
        imageUrl: 'https://i.scdn.co/image/7db34c8aace6feb91f38601bb75e6b3301b4657a',
        albumsId: [7, 17]
      }
    },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    playlistForm: [“Playlist cannot be empty"]
  },
  session: { currentUserId: 25 }
 }