# Welcome to the soundCloud wiki! 

## Database Schema
<img width="1004" alt="Screen Shot 2022-07-22 at 1 58 13 PM" src="https://user-images.githubusercontent.com/101391912/180568786-9b72f1ec-91ed-4588-bb88-c26f6b7ff514.png">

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



