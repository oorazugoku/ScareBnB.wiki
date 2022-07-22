```js
store = {
    session: {},
    users: {
        userId: { userData }
    },
    spots: {
        spotId: { spotData },
        reviews:{
            reviewId: { reviewData }
        },
        images: {
            imageId: { imageData }
        },
        bookings: {
            bookingId: {
                bookingData,
                    user: { bookingUserData },
                    spot: { spotData }
            }
        }
    }
}
```