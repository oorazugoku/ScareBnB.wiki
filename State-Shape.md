```js
store = {
    session: {},
    users: {
        userId: { userData }
    },
    spots: {
        spotId: { spotData },
        reviews:{
            reviewId: {
                reviewData,
                images: []
            }
        },
        images: [],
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