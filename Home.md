# Welcome to the soundCloud wiki! 


## Features: 
* Songs 
* Albums
## Pseudocode for Redux State Shape 

```js
store = {
    session: {},
    songDetail: {
        songId: {
                songData,
                artist: {userData of artist},
                album: {
                    albumData,
                    artist: {userData of artist}
                }
                comments: {
                    commentId: {
                            commentData,
                            user: {userData of author}
                    },
                    optionalOrderedList: []
                }
        }
    },
    allAlbums: {
        albumId: {
            albumData,
            artist: {userData of artist}
        },
        optionalOrderedList: []
    }
}
```



