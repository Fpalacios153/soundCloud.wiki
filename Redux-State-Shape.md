## Pseudocode for Redux State Shape 


```js
store = {
    session: { id, firstName, lastName, email },
    getAllSongs: {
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
    },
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
        },
        artist: { userData of artist },
        album: {
            albumData,
            artist: { userData of artist }
        }
    },
    allAlbums: {
        albumId: {
            "id": 1,
            "userId": 1,
            "title": "Time",
            "description": "An album about time.",
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
            "previewImage": "image url"
        },
        artist: { userData of artist }
    },
    getAlbumDetails: {
        albumId: {
            "id": 1,
            "userId": 1,
            "title": "Time",
            "description": "An album about time.",
            "createdAt": "2021-11-19 20:39:36",
            "updatedAt": "2021-11-19 20:39:36",
            "previewImage": "image url",
            "Artist": {
                "id": 1,
                "username": "JohnSmith",
                "previewImage": "image url"
            },
            "Songs": [
                {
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
            ]
        }
    }
}
```