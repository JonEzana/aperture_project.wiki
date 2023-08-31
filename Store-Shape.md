
# Aperture - Store Shape
```
store = {
    session: {},
    users: {
        allUsers: {
            [userId]: {
               userData
            }
        },
        singleUser: {
            userData
        }
    }
    photos: {
        allPhotos: {
            [photoId]: {
                photoData
            }
        },
        singlePhoto: {
            photoData,
            Owner: {
                ownerData
            }
        },
        currentUserPhotos: {
            [photoId]: {
                photoData
            }
        }
    },
    albums: {
        allAlbums: {
            [albumId]: {
                albumData
            }
        },
        singleAlbum: {
            [albumId]: {
                albumData,
                Owner: {
                    ownerData
                },
                photos: {
                    [photoId]: {
                        photoData
                    }
                }
            }
        },
        currentUserAlbums: {
            [albumId]: {
                albumData,
                Owner: {
                    ownerData
                },
                photos: {
                    [photoId]: {
                        photoData
                    }
                }
            }
        }
    },
    comments: {
        userComments: {
            [commentId]: {
                commentData,
                Owner: {
                    ownerData
                },
                Photo: {
                    photoData
                }
            }
        },
        photoComments: {
            [commentId]: {
                commentData,
                Owner: {
                    ownerData
                }
            }
        }
    },
    favorites: {
        user: {
            [userId]: {
                [] //empty list, can append/remove photoId whenever user likes/unlikes photo
            }
        },
        photo: {
            [photoId]: {
                0 //integer, can increment/decrement everytime photo is liked/unliked
            }
        }
    }
  };
  

```