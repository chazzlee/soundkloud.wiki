```js
const state = {
  auth: {
    current: {
      id: 1,
      email: "demo@demo.com",
      displayName: "Demo User",
      age: 100,
      gender: "none",
      location: null,
      slug: "demo-user",
      photo: "https://path-to-photo.url",
    },
  },
  discover: {
    error: null,
    loading: false,
    loaded: false,
    entities: {
      recentlyPlayed: {
        1: {
          id: 1,
          title: "Pry To",
          artist: "Dave Abbruzzese",
          privacy: "private",
          tags: [],
          cover: null,
          permalink: "/gracia/pry-to",
        },
        mostPlayed: {
          1: {
            id: 1,
            title: "Pry To",
            artist: "Dave Abbruzzese",
            privacy: "private",
            tags: [],
            cover: null,
            permalink: "/gracia/pry-to",
          },
        },
        byGenres: {
          pop: {
            1: {
              id: 1,
              title: "Pry To",
              artist: "Dave Abbruzzese",
              privacy: "private",
              tags: [],
              cover: null,
              permalink: "/gracia/pry-to",
            },
          },
          rock: {
            1: {
              id: 1,
              title: "Pry To",
              artist: "Dave Abbruzzese",
              privacy: "private",
              tags: [],
              cover: null,
              permalink: "/gracia/pry-to",
            },
          },
        },
      },
    },
    tracks: {
      error: null,
      loading: false,
      loaded: true,
      current: null,
      nowPlaying: null,
      entities: {
        1: {
          id: 1,
          title: "Pry To",
          artist: "Dave Abbruzzese",
          privacy: "private",
          tags: [],
          cover: null,
          permalink: "/gracia/pry-to",
          replies: [],
        },
      },
    },
    genres: {
      error: null,
      loading: false,
      loaded: true,
      entities: {
        15: {
          id: 15,
          label: "Metal",
          name: "metal",
        },
      },
    },
  },
};

```
