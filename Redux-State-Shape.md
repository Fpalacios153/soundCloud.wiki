## Pseudocode for Redux State Shape 

```js
store = {
    session: {},
    songDetail: {
        songId: { 
                  "id": 1,
                  "userId": 1,
                  "albumId": 1,
                  "title": "Yesterday",
                  "description": "A song about the past.",
                  "url": "audio url",
                  "createdAt": "2021-11-19 20:39:36",
                  "updatedAt": "2021-11-19 20:39:36",
                  "previewImage": "image url"
}
}
                artist: {userData of artist},
                album: {
                    albumData,
                    artist: {userData of artist}
                }
              
        }
    },
    allAlbums: {
        albumId: {
            albumData,
            artist: {userData of artist}
        }    }
}
```