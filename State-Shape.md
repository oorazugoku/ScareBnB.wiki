```js
store = {
    session: {
        users: {
            userId: {
                id,
                username,
                email
             }
        },
    },
    spots: {
        spotId: {
            id,
            ownerId,
            address,
            city,
            state,
            country,
            lat,
            lng,
            name,
            description,
            price,
            previewImgId,
            numReviews,
            avgStarRating,
            createdAt,
            updatedAt,
            Owner: {
                id,
                username,
                firstName,
                lastName,
                createdAt
            },
            Images: [...images]
        },
    },
    images: {},
    reviews:{
        reviewId: {
            id,
            userId,
            spotId,
            review,
            stars,
            createdAt,
            updatedAt,
            Images: [...images],
            User: {
                id,
                username,
                firstName,
                lastName,
                createdAt
                }
            }

    }
}

```