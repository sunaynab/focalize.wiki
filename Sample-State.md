### Sample State

```
{
  entities: {
    photos: {
      1: {
        id: 1,
        image_url: "/assets/12398.jpg",
        user_id: 11,
      },
      2: {
        id: 2,
        image_url: "/assets/12356.jpg",
        user_id: 13,
      },
      3: {
        id: 3,
        image_url: "/assets/12310.jpg",
        user_id: 19,
      }
    },
    users: {
      11: {
        id: 11,
        username: "photo_lvr",
        profile_image_url: "https://unsplash.com/search/photos/photo?photo=0rZ2-QWtkwY",
        following_user_ids: [23, 25],
        followers_user_ids: [25],
        current_user_follows: false
      }
      23: {
        id: 23,
        username: "dslr_only",
        profile_image_url: "https://images.unsplash.com/photo-1495558761807-e324eceafffa?ixlib=rb-0.3.5&q=80&fm=jpg&crop=entropy&cs=tinysrgb&w=1080&fit=max&s=1d041d3178e83b1be7f3235c57c40233",
        following_user_ids: [25],
        followers_user_ids: [11],
        current_user_follows: false
      },
      25: {
        id: 25,
        username: "hd_photos",
        profile_image_url: "https://unsplash.com/search/photos/photo?photo=U78HhHYBF7c",
        following_user_ids: [11],
        followers_user_ids: [23, 11],
        current_user_follows: true
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    photoForm: ["You must upload at least one photo"],
  },
  session: {
    currentUser: {
      id: 23,
      username: "dslr_only",
      profile_image_url: "https://images.unsplash.com/photo-1495558761807-e324eceafffa?ixlib=rb-0.3.5&q=80&fm=jpg&crop=entropy&cs=tinysrgb&w=1080&fit=max&s=1d041d3178e83b1be7f3235c57c40233",
      following_user_ids: [25],
      followers_user_ids: [11]
    }
  }
}

```
